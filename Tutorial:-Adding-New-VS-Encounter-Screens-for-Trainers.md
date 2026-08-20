If you're working on a ROM hack of your own, it wouldn't hurt to add more visuals. Thankfully, we're able to add and assign new VS encounter effects to existing Trainers. We will be giving the Rival a VS effect (like the Gym Leaders for example):

In `src\enc_effects.c`, look for the `enum EncEffectsPairID {` table. You should be able to find `ENCEFF_RIVAL` already defined.

```
enum EnEffectsPairID {
    ...

    ENCEFF_ELITE_FOUR_AARON,
    ENCEFF_ELITE_FOUR_BERTHA,
    ENCEFF_ELITE_FOUR_FLINT,
    ENCEFF_ELITE_FOUR_LUCIAN,
    ENCEFF_CHAMPION_CYNTHIA,

    ENCEFF_RIVAL,

    ENCEFF_SHAYMIN,
    ...
};
```

Then, keep scrolling until you find 

```
static const EncEffectsPair sEncEffectsTable[35] = {
    ...

    [ENCEFF_ELITE_FOUR_LUCIAN] = { ENCEFF_CUTIN_ELITE_FOUR_LUCIAN, BATTLE_ELITE_FOUR_sseq },
    [ENCEFF_CHAMPION_CYNTHIA] = { ENCEFF_CUTIN_CHAMPION_CYNTHIA, BATTLE_CHAMPION_sseq },
    [ENCEFF_RIVAL] = { ENCEFF_CUTIN_USE_LOCAL, BATTLE_RIVAL_sseq },
    [ENCEFF_SHAYMIN] = { ENCEFF_CUTIN_MYTHICAL, BATTLE_WILD_POKEMON_sseq },
    ...
};
```
Change the following:

```diff
-   [ENCEFF_RIVAL] = { ENCEFF_CUTIN_USE_LOCAL, BATTLE_RIVAL_sseq },
+   [ENCEFF_RIVAL] = { ENCEFF_CUTIN_RIVAL, BATTLE_RIVAL_sseq },
```

Now go to `include\enc_effects.h` and define the new cut in under `ENCEFF_CUTIN_DOUBLE,`, and just before `ENCEFF_CUTIN_USE_LOCAL = 0xFFFF,`:

```diff
enum EncEffectCutIn {
     ...
     ENCEFF_CUTIN_FRONTIER,
     ENCEFF_CUTIN_DOUBLE,

+    // Custom effects
+    ENCEFF_CUTIN_RIVAL,

     ENCEFF_CUTIN_USE_LOCAL = 0xFFFF,
};

```

Go over to `src\overlay005\encounter_effect.c` and add the following:

```diff
   ...
   static const SysTaskFunc sEncounterEffectTaskFuncs[] = {
      ...
      EncounterEffect_Frontier,
-     EncounterEffect_Double
+     EncounterEffect_Double,
+     EncounterEffect_Rival
   };
```

Go over to `include\overlay005\encounter_effect_core.h` and add in the following:

```diff
   ...
   void EncounterEffect_GalacticBoss(SysTask *task, void *param);
   void EncounterEffect_Mythical(SysTask *task, void *param);
   void EncounterEffect_Legendary(SysTask *task, void *param);
+  void EncounterEffect_Rival(SysTask *task, void *param);
   void EncounterEffect_LeaderRoark(SysTask *task, void *param);
   void EncounterEffect_LeaderGardenia(SysTask *task, void *param);
   ...
```

Now head over to `src\overlay005\encounter_effect_core.c` and create the following new table to configure the Rival's VS effect:``

```diff
    ...
    #define GYM_LEADER(NAME) (TRAINER_CLASS_LEADER_##NAME - TRAINER_CLASS_LEADER_ROARK)

+   static const GymLeaderEncounterParam sCustomMugshotParams[1] = {
+       {
+           .endX = 214 * FX32_ONE,
+           .trainerID = 246,
+           .trainerClass = TRAINER_CLASS_RIVAL,
+           .unused = 1,
+           .mugshotPlttIdx = rival_mugshot_NCLR,
+           .mugshotTileIdx = rival_mugshot_NCGR,
+           .mugshotCellIdx = rival_mugshot_cell_NCER,
+           .mugshotAnimIdx = rival_mugshot_anim_NANR,
+           .bannerPlttIdx = rival_banner_NCLR,
+           .bannerTileIdx = rival_banner_NCGR,
+           .bannerTilemapIdx = rival_banner_NSCR,
+           .padding = 0,
+       },
+   };

```

Now, we must add in some code that fetches the Rival's given name from the save file:

```diff
        ...
        return v2;
    }

+   static String *EncounterEffect_GetRivalName(enum HeapID heapID)
+   {
+       StringTemplate *template;
+       MessageLoader *messageLoader;
+       String *result;
+       String *message;
+
+       messageLoader = MessageLoader_Init(MSG_LOADER_LOAD_ON_DEMAND, NARC_INDEX_MSGDATA__PL_MSG, TEXT_BANK_UNK_0359, heapID);
+       template = StringTemplate_Default(heapID);
+       result = String_Init(128, heapID);
+       message = String_Init(128, heapID);
+       MessageLoader_GetString(messageLoader, 0, message);
+
+       const SaveData *saveData = SaveData_Ptr();
+       StringTemplate_SetRivalName(template, 0, saveData);
+       StringTemplate_Format(template, result, message);
+
+       MessageLoader_Free(messageLoader);
+       StringTemplate_Free(template);
+       String_Free(message);
+       return result;
+   }
```

Now do this (This is only needed specifically for the Rival):

```diff
static BOOL EncounterEffect_GymLeader(EncounterEffect *encEffect, enum HeapID heapID, const GymLeaderEncounterParam *param)
{
     ...
     switch (encEffect->state) {
     case 0:
         encEffect->param = Heap_Alloc(heapID, sizeof(GymLeaderEncounterEffect));
         memset(encEffect->param, 0, sizeof(GymLeaderEncounterEffect));
         leaderEncEffect = encEffect->param;

         Graphics_LoadPaletteFromOpenNARC(encEffect->narc, 11, 0, 2 * 0x20, 0x20, heapID);

         GXLayers_EngineAToggleLayers(GX_PLANEMASK_BG2, FALSE);
         Window_Add(encEffect->fieldSystem->bgConfig, &leaderEncEffect->unk_2E0, 2, 0, 10, 16, 2, 2, 1);
         Window_FillTilemap(&leaderEncEffect->unk_2E0, 0);
-        trainerName = EncounterEffect_GetGymLeaderName(param->trainerID, heapID);

+        if (param->trainerClass == TRAINER_CLASS_RIVAL) {
+            trainerName = EncounterEffect_GetRivalName(heapID);
+        }
+        else {
+        trainerName = EncounterEffect_GetGymLeaderName(param->trainerID, heapID);
+        }
         Text_AddPrinterWithParamsAndColor(&leaderEncEffect->unk_2E0, FONT_SYSTEM, trainerName, 0, 0, TEXT_SPEED_INSTANT, TEXT_COLOR(1, 2, 0), NULL);
         String_Free(trainerName);

         ...
```
Now do this:

```diff
...
      return 0;
   }

+  void EncounterEffect_Rival(SysTask *task, void *param)
+  {
+      EncounterEffect *encEffect = param;
+      BOOL done = EncounterEffect_GymLeader(encEffect, HEAP_ID_FIELD1, &sCustomMugshotParams[0]);
+
+      if (done == TRUE) {
+          EncounterEffect_Finish(encEffect, task);
+      }
+  }

   void EncounterEffect_LeaderRoark(SysTask *task, void *param)
   {
       EncounterEffect *encEffect = param;
       BOOL done = EncounterEffect_GymLeader(encEffect, HEAP_ID_FIELD1, &sGymLeaderEncounterParams[0]);

       if (done == TRUE) {
           EncounterEffect_Finish(encEffect, task);
       }
   }

   void EncounterEffect_LeaderGardenia(SysTask *task, void *param)
   ...
```

Last but not least, the fun part:

Head over to `res\trainers\classes\rival` and paste your mugshot and banner files in there. I've provided the following at the bottom of this tutorial:

`banner.png`

<img width="128" height="32" alt="banner" src="https://github.com/user-attachments/assets/18d626fe-f5ef-46fc-a265-5b09169fd3d9" />

`mugshot.png`

<img width="96" height="64" alt="mugshot" src="https://github.com/user-attachments/assets/2082460b-8dcb-4793-a6dd-5a02471aa2e3" />

`mugshot_anim.json`

[mugshot_anim.json](https://github.com/user-attachments/files/31280352/mugshot_anim.json)

`mugshot_cell.json`

[mugshot_cell.json](https://github.com/user-attachments/files/31280356/mugshot_cell.json)

Your rival should now have their own VS screen before battle, enjoy!

<img width="512" height="384" alt="image" src="https://github.com/user-attachments/assets/157f7c15-4684-48e9-aacb-eefefbcffcec" />
