# Use HMs Without Teaching the Move
*Author: Senate*

One of the most common criticisms of generation 4's Sinnoh is that Hidden Machine (HM) usage is excessive. Requiring the player to sacrifice upwards of 8 move slots -- two entire Pokémon's move slots -- is ridiculous and puts further pressure on teambuilding.

An alternative to the current system that requires players to teach the HM move is one where a simple check is run to find a Pokémon that can learn the move in the party whenever an HM is used in the field, and then using that Pokémon during the HM animation instead.

Special thanks to Alphamy Cadilius for doing the HeartGold implementation for our project that helped start the process here for Platinum.

## Determining What Pokémon Can Use An HM

The script command ``FindPartySlotWithMove`` that is used in ``res/field/scripts/scripts_field_moves.s`` finds the first party slot of a Pokémon that knows a specific move. This implementation only checks if the Pokémon already knows the move, not if it can learn the move. So, a new script command should be made to accomplish that.

To add a new script command, first make a new entry in ``gFieldScriptCommands`` in ``include/data/field/script_commands.h``, such as:

```C
ScriptCommandTableEntry(SCRCMD_CHECKTMHMCOMPATIBILITY, ScrCmd_CheckTMHMCompatibility)
```

Now, create a macro in ``asm/macros/scrcmd.inc`` to be able to use it in script files, like so:

```
.macro CheckTMHMMoveCompatibility move, slot, result
    .short SCRCMD_CHECKTMHMCOMPATIBILITY
    .short \move
    .short \slot
    .short \result
    .endm
```

This command will take three arguments, those being the move you want to check for (don't worry, we will convert it to a TM/HM ID later on), the resulting slot in the party of the first Pokémon that can learn the move, and the result (whether or not the move could be learned by any party member).

Now, we must define the function that will be used when this macro is used in the script. In ``src/scrcmd.c``, add the following code for this new script command:

```C
static BOOL ScrCmd_CheckTMHMMoveCompatibility(ScriptContext *ctx)
{
    u16 move = ScriptContext_GetVar(ctx);
    u16 *slot = ScriptContext_GetVarPointer(ctx);
    u16 *result = ScriptContext_GetVarPointer(ctx);

    Party *party = SaveData_GetParty(ctx->fieldSystem->saveData);
    for (int i = 0; i < party->currentCount; i++) {
        Pokemon *mon = Party_GetPokemonBySlotIndex(party, i);
        *result = Pokemon_CanLearnTM(mon, Item_TMHMForMove(move));
        if (*result) {
            *slot = i;
            break;
        }
    }
    return FALSE;
}
```

Don't forget to also add a declaration for this function in ``include/scrcmd_party.h``:

```C
BOOL ScrCmd_CheckTMHMMoveCompatibility(ScriptContext *ctx);
```

This function includes a custom function as well, ``Item_TMHMForMove``, which will find the TM or HM item ID for a given move. We must also define this function.

In ``src/item.c``, wherever you'd like to add it, add the following:

```C
u16 Item_TMHMForMove(u16 move)
{
    for (int i = 0; i < NELEMS(sTMHMMoves); i++) {
        if (move == sTMHMMoves[i]) {
            return i;
        }
    }
    return 0xFFFF; // failed to find a TM associated with the move passed in
}
```
Note: proper usage of this function means that it should never return ``0xFFFF``, but it is there regardless as a return value that will not match a TM or HM ID in case you erroneously pass in a move that does not have an associated TM or HM.

Don't forget to add this declaration, too, in ``include/item.h``:

```C
u16 Item_TMHMForMove(u16 move);
```

We now have a script command that will scan the player's party and find the first Pokémon that is capable of learning a TM or HM move!

## Modifying the Party Menu

A caveat of this approach is that you can end up with the party menu not showing the HM move since you have not required the player to teach the HM to their Pokémon. We must modify the party menu code to add the moves to the list if the Pokémon can learn them to avoid making the player have to teach the move anyway.


In ``src/applications/party_menu/main.c``, ``GetContextMenuEntriesForPartyMon`` handles adding those moves to the list that appears when selecting a Pokémon. Include this helper function somewhere in this file above ``GetContextMenuEntriesForPartyMon``:

```C
BOOL CheckIfInList(u16 value, u16 array[], u32 size)
{
    for (u32 i = 0; i < size; i++)
    {
        if (value == array[i])
        {
            return TRUE;
        }
    }
    return FALSE;
}
```

We will use this in a moment to more easily check if a Pokémon's move matches one in an array of field moves. Now, we can edit ``GetContextMenuEntriesForPartyMon``:

```diff
static u8 GetContextMenuEntriesForPartyMon(PartyMenuApplication *application, u8 *menuEntriesBuffer)
{
    Pokemon *mon = Party_GetPokemonBySlotIndex(application->partyMenu->party, application->currPartySlot);
+   Bag *bag = SaveData_GetBag(SaveData_Ptr());
    u16 move;
    u8 fieldMoveIndex = 0, i, count = 0, fieldEffect;

    menuEntriesBuffer[count] = 1;
    count++;

+     // TMs to include if the pokemon can learn them
+     u16 tmsToInclude[] = {ITEM_HM02, ITEM_TM70, ITEM_TM28, ITEM_HM05}; // fly, flash, dig, defog
+ 
+     // Moves to include only if the pokemon knows them
+     u16 movesIncludedIfLearned[] = {MOVE_SWEET_SCENT, MOVE_SOFTBOILED, MOVE_CHATTER, MOVE_TELEPORT};

    if (FieldSystem_IsInBattleTowerSalon(application->partyMenu->fieldSystem) == FALSE) {
        if (application->partyMembers[application->currPartySlot].isEgg == FALSE) {

-           for (i = 0; i < 4; i++) {
-               move = (u16)Pokemon_GetValue(mon, MON_DATA_MOVE1 + i, NULL);
-
-               if (move == 0) {
-                   break;
-               }

+           // add Fly, Flash, and Dig if the mon can learn the moves
+           for (i = 0; i < NELEMS(tmsToInclude); i++) {
+               BOOL compatible = Pokemon_CanLearnTM(mon, Item_TMHMNumber(tmsToInclude[i]));
+               if (!compatible) {
+                   continue; // check the next iteration in the loop
+               }
+               move = Item_MoveForTMHM(tmsToInclude[i]);
+               fieldEffect = GetFieldMoveIndex(move);
+               if (fieldEffect != 0xFF) {
+                   BOOL hasTMHM = Bag_CanRemoveItem(bag, tmsToInclude[i], 1, HEAP_ID_PARTY_MENU);
+                   if (hasTMHM) {
+                       menuEntriesBuffer[count] = fieldEffect;
+                       count++;
+                       PartyMenu_SetKnownFieldMove(application, move, fieldMoveIndex);
+                       fieldMoveIndex++;
+                   }
+               }
+           }
+
+           // add the other field moves if the pokemon knows them
+           for (i = 0; i < 4; i++) {
+               move = Pokemon_GetValue(mon, MON_DATA_MOVE1 + i, NULL);
+               if (CheckIfInList(move, movesIncludedIfLearned, NELEMS(movesIncludedIfLearned))) {
+                   fieldEffect = GetFieldMoveIndex(move);
+                   if (fieldEffect != 0xFF) {
+                       menuEntriesBuffer[count] = fieldEffect;
+                       count++;
+                       PartyMenu_SetKnownFieldMove(application, move, fieldMoveIndex);
+                       fieldMoveIndex++;
+                   }
+               }
+           }
...
```

This function has now been changed to only add TMs and HMs if both the Pokémon can learn the move, and if the player has the item. This is an extra check to restrict the player from using HMs early, but you can remove this has-item requirement if you want and just keep the Badge check later. Additionally, it adds the field moves such as Sweet Scent if the Pokémon knows the move since there is no associated TM or HM with the move.

IMPORTANT: No Pokémon as of generation 4 is capable of learning more than 4 of these moves, but if you add Pokémon from later generations that are able to, and/or allow Pokémon from the first four generations to learn more than 4 of these moves, you will have to edit the display code because of the space needed for drawing the move names in the menu.

## Editing the Field Scripts

Finally, it's time to actually edit the scripts that are used by the HMs to check whether the player can use the move.

In ``res/field/scripts/scripts_field_moves.s``, there is a ``ScriptEntry`` for each HM, including some that are exclusively called for when the HM is used from the party menu. Since we just replaced how the party menu generates what HMs to display, we can actually blank out ``FieldMoves_Fog_Unused``, ``FieldMoves_Dummy``, ``FieldMoves_UseCutFromMenu``, ``FieldMoves_UseRockSmashFromMenu``, ``FieldMoves_UseStrengthFromMenu``, ``FieldMoves_UseRockClimbFromMenu``, ``FieldMoves_UseSurfFromMenu``, and ``FieldMoves_UseWaterfallFromMenu`` since they will never be used in game. Do not delete their ``ScriptEntry``s as this will shift the script indices and you will then have to adjust what scripts are called elsewhere in the code when an HM such as Defog is queued from the menu.

Thus, the ``ScriptEntry``s we will be focusing on are those for Cut, Rock Smash, Strength, Rock Climb, Surf, Defog, Waterfall, and Flash.

I will use ``FieldMove_CutTree`` as an example as all of these follow a similar format. I have updated the function labels to be clearer than ``_008E`` and other such nomenclature due to the script file not being fully documented at this time. Thus, yours may look a bit different than mine, but focus on the green and red lines.

```diff
FieldMoves_CutTree:
    PlaySE SEQ_SE_CONFIRM
    LockAll
    FacePlayer
-   FindPartySlotWithMove VAR_RESULT, MOVE_CUT
-   GoToIfEq VAR_RESULT, 6, _008E
+   CheckTMHMMoveCompatibility MOVE_CUT, VAR_0x8004, VAR_RESULT
+   GoToIfEQ VAR_RESULT, FALSE, _CannotUseCut
+   CheckItem ITEM_HM01, 1, VAR_RESULT
+   GoToIfNe VAR_RESULT, TRUE, _CannotUseCut
    CheckBadgeAcquired BADGE_ID_FOREST, VAR_RESULT
    GoToIfEq VAR_RESULT, 0, _CannotUseCut
    Message FieldMoves_Text_WouldYouLikeToUseCut
    ShowYesNoMenu VAR_RESULT
    GoToIfEq VAR_RESULT, MENU_YES, _UseCut
    CloseMessage
    GoTo _ReleaseAll
    End

_CannotUseCut:
    Message FieldMoves_Text_TreeLooksLikeCanBeCut
    GetCurrentMapID VAR_0x8004
    CallIfEq VAR_0x8004, 203, _014A
    WaitButton
    CloseMessage
    GoTo _ReleaseAll
    End

_UseCut:
-   FindPartySlotWithMove VAR_RESULT, MOVE_CUT
-   SetVar VAR_0x8004, VAR_RESULT
-   BufferPartyMonNickname 0, VAR_RESULT
+   BufferPartyMonNickname 0, VAR_0x8004
    Message FieldMoves_Text_PokemonUsedCut
    CloseMessage
    ScrCmd_0C5 VAR_0x8004 // HM summon animation with the Pokémon at slot VAR_0x8004
    ScrCmd_29E 0, VAR_0x8005
    WaitTime 7, VAR_RESULT
    RemoveObject VAR_LAST_TALKED
    GetCurrentMapID VAR_0x8004
    CreateJournalEvent LOCATION_EVENT_USED_CUT, VAR_0x8004, 0, 0, 0
_CutLoop:
    WaitTime 1, VAR_RESULT
    GoToIfEq VAR_0x8005, 0, _CutLoop
    GoTo _ReleaseAll
    End

_ReleaseAll:
    ReleaseAll
    End
```

Notice how all that changes is that ``FindPartySlotWithMove`` is replaced with our new script command, ``CheckTMHMMoveCompatibility``, and that we also check for the associated HM in the bag. Again, you can remove this additional check for the item if you want.

Since our script command returns the slot of the Pokémon into the second argument, ``VAR_0x8004``, we can remove some extra lines in red that find the slot again. I recommend keeping it set to ``VAR_0x8004`` when you use ``CheckTMHMMoveCompatibility`` since many of the usages of ``ScrCmd_0C5`` already use ``VAR_0x8004`` -- it will make your life a little easier. 

IMPORTANT: for the menu-use scripts, such as Defog and Flash, the code returns the Pokémon slot to ``VAR_0x8000``, and thus you will see ``ScrCmd_0C5 VAR_0x8000`` in those scripts instead. Simply including ``CheckTMHMMoveCompatibility MOVE_CUT, VAR_0x8004, VAR_RESULT`` in those scripts and then updating ``ScrCmd_0C5 VAR_0x8000`` to ``ScrCmd_0C5 VAR_0x8004`` will allow you to ignore the code elsewhere and just continue to use our new implementation, despite the redundancy in checking for the slot again. An example of what I mean:

```diff

FieldMoves_UseDefogFromMenu:
    LockAll
-   BufferPartyMonNickname 0, VAR_0x8000
+   CheckTMHMCompatibility MOVE_DEFOG, VAR_0x8004, VAR_RESULT
+   BufferPartyMonNickname 0, VAR_0x8004
    Message FieldMoves_Text_PokemonUsedDefog
    CloseMessage
-   ScrCmd_0C5 VAR_0x8000
+   ScrCmd_0C5 VAR_0x8004
    Defog 1
```

# Need More Help?

You can view my fork at ``https://github.com/FrozenMetroid/pokeplatinum.git`` and check out those files to see how I handled things if that's any help.

Thank you!