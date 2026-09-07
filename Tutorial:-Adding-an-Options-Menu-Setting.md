Checkout [#db7bd1c](https://github.com/monakaibrahim-cmyk/pokeplatinum/commit/db7bd1c49553b9c0b1f0dfb399dbef51101379da)

This guide adds `gaugeUpdate` setting as the example. A setting has four parts:

1. Stored values and constants.
2. A field in `Options`, plus getter and setter functions.
3. Menu text and menu registration.

## Files To Modify

| Purpose | File |
| --- | --- |
| Option value constants | [`include/constants/game_options.h`](../include/constants/game_options.h) |
| Saved option layout and API declarations | [`include/game_options.h`](../include/game_options.h) |
| Defaults, getters, and setters | [`src/game_options.c`](../src/game_options.c) |
| Menu entries, saving, and scrolling | [`src/applications/options_menu.c`](../src/applications/options_menu.c) |
| Menu labels, choices, and descriptions | [`res/text/options_menu.json`](../res/text/options_menu.json) |

Generated files under `build/` are outputs. Edit the source files above instead.

## Add the Option Values

For a two-choice setting, add an enum to [`include/constants/game_options.h`](../include/constants/game_options.h). The existing gauge setting looks like this:

```diff
+enum GuageUpdate {
+    OPTIONS_GAUGE_NORMAL = 0,
+    OPTIONS_GAUGE_INSTANT
+};
```

The first value should normally be `0`, because the setting is stored in an `Options` bitfield.

## Add Storage and a Default

Add the field to [`include/game_options.h`](../include/game_options.h). Two choices require one bit.

```diff
 typedef struct Options {
     u16 textSpeed : 4;
     u16 soundMode : 2;
+    u16 gaugeUpdate : 2;
     u16 battleStyle : 1;
     u16 battleScene : 1;
     u16 buttonMode : 2;
     u16 frame : 5;
     u16 : 1;
 } Options;
```

Keep the bitfields within the existing `u16` layout unless save-data compatibility is handled deliberately.

## Add the Getter and Setter

Declare the functions in [`include/game_options.h`](../include/game_options.h):

```diff
+int Options_GaugeUpdate(const Options *options);
+void Options_SetGaugeUpdate(Options *options, enum GuageUpdate mode);
```

Add the Function in [`include/game_options.c`](../include/game_options.c)

```diff
+void Options_SetGaugeUpdate(Options *options, enum GuageUpdate mode)
+{
+    options->gaugeUpdate = mode;
+}
```

## Add Text Entries

Edit [`res/text/options_menu.json`](../res/text/options_menu.json). Add the label, choices, and description using the same JSON structure as the existing gauge entries.

```diff
+{
+  "id": "OptionsMenu_Text_GaugeUpdateLabel",
+  "en_US": "HP/EXP BAR GAUGE"
+},
+{
+  "id": "OptionsMenu_Text_GaugeUpdateNormal",
+  "en_US": "NORMAL"
+},
+{
+  "id": "OptionsMenu_Text_GaugeUpdateInstant",
+  "en_US": "INSTANT"
+},
+{
+  "id": "OptionsMenu_Text_GaugeUpdateDescription",
+  "en_US": [
+    "Choose between Normal Gauge Update or\n",
+    "Instant Gauge Update."
+  ]
+}
```

Update [`src/applications/options_menu.c`](../src/applications/options_menu.c). The enum, union, labels, descriptions, choice counts, and first-choice IDs are parallel lists. Keep the gauge entry in the same position in every list.

```diff
 enum OptionsMenuEntryID {
     ENTRY_TEXT_SPEED = 0,
     ENTRY_SOUND_MODE,
+    ENTRY_GAUGE_UPDATE,
     ENTRY_BATTLE_SCENE,
     ENTRY_BATTLE_STYLE,
     ENTRY_BUTTON_MODE,
     ENTRY_MESSAGE_BOX_FRAME,
     ENTRY_CLOSE,
 
     MAX_ENTRIES,
 };
```

```diff
         struct {
             OptionsMenuEntry textSpeed;
             OptionsMenuEntry soundMode;
+            OptionsMenuEntry gaugeUpdate;
             OptionsMenuEntry battleScene;
             OptionsMenuEntry battleStyle;
             OptionsMenuEntry buttonMode;
             OptionsMenuEntry messageBoxStyle;
             OptionsMenuEntry close;
         };
```

Use the complete parallel arrays below. The gauge entry must have matching indexes in all four arrays:

```diff
static const u8 sEntryLabels[MAX_ENTRIES] = {
    OptionsMenu_Text_TextSpeedLabel,
    OptionsMenu_Text_SoundModeLabel,
+    OptionsMenu_Text_GaugeUpdateLabel,
    OptionsMenu_Text_BattleSceneLabel,
    OptionsMenu_Text_BattleStyleLabel,
    OptionsMenu_Text_ButtonModeLabel,
    OptionsMenu_Text_MessageBoxStyleLabel,
    OptionsMenu_Text_CloseLabel,
};

static const int sNumChoicesPerEntry[MAX_ENTRIES] = {
    3,
    2,
+    2,
    2,
    2,
    3,
    20,
    0,
};

static const u8 sFirstChoicePerEntry[MAX_ENTRIES] = {
    OptionsMenu_Text_TextSpeedSlow,
    OptionsMenu_Text_SoundModeStereo,
+    OptionsMenu_Text_GaugeUpdateNormal,
    OptionsMenu_Text_BattleSceneOn,
    OptionsMenu_Text_BattleStyleShift,
    OptionsMenu_Text_ButtonModeNormal,
    OptionsMenu_Text_MessageBoxStyle_01,
    NULL,
};

static const u8 sEntryDescriptions[MAX_ENTRIES] = {
    OptionsMenu_Text_TextSpeedDescription,
    OptionsMenu_Text_SoundModeDescription,
+    OptionsMenu_Text_GaugeUpdateDescription,
    OptionsMenu_Text_BattleSceneDescription,
    OptionsMenu_Text_BattleStyleDescription,
    OptionsMenu_Text_ButtonModeDescription,
    OptionsMenu_Text_MessageBoxStyleDescription,
    OptionsMenu_Text_CloseDescription,
};
```

## Connect Loading and Saving

Search for each complete function below in `src/applications/options_menu.c`.

```diff
BOOL OptionsMenu_Init(ApplicationManager *appMan, int *state)
{
    OptionsMenuData *menuData = NULL;
    Options *options = ApplicationManager_Args(appMan);

    Heap_Create(HEAP_ID_APPLICATION, HEAP_ID_OPTIONS_MENU, HEAP_ALLOCATION_SIZE);

    menuData = ApplicationManager_NewData(appMan, sizeof(OptionsMenuData), HEAP_ID_OPTIONS_MENU);
    memset(menuData, 0, sizeof(OptionsMenuData));

    menuData->options.textSpeed = Options_TextSpeed(options);
+    menuData->options.gaugeUpdate = Options_GaugeUpdate(options);
    menuData->options.battleScene = Options_BattleScene(options);
    menuData->options.battleStyle = Options_BattleStyle(options);
    menuData->options.soundMode = Options_SoundMode(options);
    menuData->options.buttonMode = Options_ButtonMode(options);
    menuData->options.messageBoxStyle = Options_Frame(options);
    menuData->heapID = HEAP_ID_OPTIONS_MENU;
    menuData->saveOptions = options;

    RenderControlFlags_SetCanABSpeedUpPrint(FALSE);

    return TRUE;
}
```

```diff
BOOL OptionsMenu_Exit(ApplicationManager *appMan, int *state)
{
    OptionsMenuData *menuData = ApplicationManager_Data(appMan);

    if (menuData->saveSelections == 1) {
        menuData->options.textSpeed = menuData->entries.textSpeed.selected;
+        menuData->options.gaugeUpdate = menuData->entries.gaugeUpdate.selected;
        menuData->options.battleScene = menuData->entries.battleScene.selected;
        menuData->options.battleStyle = menuData->entries.battleStyle.selected;
        menuData->options.soundMode = menuData->entries.soundMode.selected;
        menuData->options.buttonMode = menuData->entries.buttonMode.selected;
        menuData->options.messageBoxStyle = menuData->entries.messageBoxStyle.selected;
    }

    Options_SetTextSpeed(menuData->saveOptions, menuData->options.textSpeed);
+    Options_SetGaugeUpdate(menuData->saveOptions, menuData->options.gaugeUpdate);
    Options_SetBattleScene(menuData->saveOptions, menuData->options.battleScene);
    Options_SetBattleStyle(menuData->saveOptions, menuData->options.battleStyle);
    Options_SetSoundMode(menuData->saveOptions, menuData->options.soundMode);
    Options_SetButtonMode(menuData->saveOptions, menuData->options.buttonMode);
    Options_SetFrame(menuData->saveOptions, menuData->options.messageBoxStyle);
    Sound_SetPlaybackMode(menuData->options.soundMode);
    Options_SetSystemButtonMode(NULL, menuData->options.buttonMode);

    RenderControlFlags_SetCanABSpeedUpPrint(TRUE);

    ApplicationManager_FreeData(appMan);
    Heap_Destroy(menuData->heapID);

    return TRUE;
}
```

```diff
static void LoadAllEntryChoices(OptionsMenuData *menuData)
{
    u16 i, j;
    for (i = 0; i < MAX_ENTRIES; i++) {
        menuData->entries.asArray[i].numChoices = sNumChoicesPerEntry[i];
        for (j = 0; j < sNumChoicesPerEntry[i]; j++) {
            menuData->entries.asArray[i].choices[j] = MessageLoader_GetNewString(menuData->msgLoader, sFirstChoicePerEntry[i] + j);
        }
    }

    menuData->entries.textSpeed.selected = menuData->options.textSpeed;
+    menuData->entries.gaugeUpdate.selected = menuData->options.gaugeUpdate;
    menuData->entries.battleScene.selected = menuData->options.battleScene;
    menuData->entries.battleStyle.selected = menuData->options.battleStyle;
    menuData->entries.soundMode.selected = menuData->options.soundMode;
    menuData->entries.buttonMode.selected = menuData->options.buttonMode;
    menuData->entries.messageBoxStyle.selected = menuData->options.messageBoxStyle;
}
```

```diff
static BOOL ChangesWereMade(OptionsMenuData *menuData)
{
    return menuData->options.textSpeed != menuData->entries.textSpeed.selected
+        || menuData->options.gaugeUpdate != menuData->entries.gaugeUpdate.selected
        || menuData->options.battleScene != menuData->entries.battleScene.selected
        || menuData->options.battleStyle != menuData->entries.battleStyle.selected
        || menuData->options.soundMode != menuData->entries.soundMode.selected
        || menuData->options.buttonMode != menuData->entries.buttonMode.selected
        || menuData->options.messageBoxStyle != menuData->entries.messageBoxStyle.selected;
}
```

The current menu applies the gauge choice immediately while Left or Right is pressed.

```diff
static void PrintEntryChoices(OptionsMenuData *menuData, u16 entry)
{
    TextColor darkGray, red, color;
    u16 i;
+    u16 displayEntry = entry - EntryListOffset(menuData);
    u8 textSpeed;
    s8 xOffset = 0;

-    Window_FillRectWithColor(&menuData->windows.entries, PIXEL_FILL(15), CHOICES_X + sEntryXOffsets[entry], entry * SINGLE_ENTRY_HEIGHT, CHOICES_WIDTH, SINGLE_ENTRY_HEIGHT);
+    Window_FillRectWithColor(&menuData->windows.entries, PIXEL_FILL(15), CHOICES_X + sEntryXOffsets[entry], displayEntry * SINGLE_ENTRY_HEIGHT, CHOICES_WIDTH, SINGLE_ENTRY_HEIGHT);

-            entry * SINGLE_ENTRY_HEIGHT,
+            displayEntry * SINGLE_ENTRY_HEIGHT,

-                entry * SINGLE_ENTRY_HEIGHT,
+                displayEntry * SINGLE_ENTRY_HEIGHT,
}
```

```diff
static void PrintEntryChoices(OptionsMenuData *menuData, u16 entry)
{
    TextColor darkGray, red, color;
    u16 i;
    u16 displayEntry = entry - EntryListOffset(menuData);
    u8 textSpeed;
    s8 xOffset = 0;

    darkGray = TEXT_COLOR(1, 2, 15);
    red = TEXT_COLOR(3, 4, 15);

    Window_FillRectWithColor(&menuData->windows.entries, PIXEL_FILL(15), CHOICES_X + sEntryXOffsets[entry], displayEntry * SINGLE_ENTRY_HEIGHT, CHOICES_WIDTH, SINGLE_ENTRY_HEIGHT);
    if (entry == ENTRY_MESSAGE_BOX_FRAME) {
        Text_AddPrinterWithParamsAndColor(&menuData->windows.entries,
            FONT_SYSTEM,
            menuData->entries.asArray[entry].choices[menuData->entries.asArray[entry].selected],
            48 + CHOICES_X,
            displayEntry * SINGLE_ENTRY_HEIGHT,
            TEXT_SPEED_NO_TRANSFER,
            red,
            NULL);
        Window_CopyToVRAM(&menuData->windows.entries);
        menuData->redrawMessageBox = TRUE;
        return;
    }

    if (entry == ENTRY_SOUND_MODE) {
        Sound_SetPlaybackMode(menuData->entries.asArray[entry].selected);
    } else if (entry == ENTRY_BUTTON_MODE) {
        Options_SetSystemButtonMode(NULL, menuData->entries.asArray[entry].selected);
    } else if (entry == ENTRY_TEXT_SPEED) {
        Options_SetTextSpeed(menuData->saveOptions, menuData->entries.asArray[entry].selected);
        PrintEntryDescription(menuData, entry, FALSE);
+    } else if (entry == ENTRY_GAUGE_UPDATE) {
+        Options_SetGaugeUpdate(menuData->saveOptions, menuData->entries.asArray[entry].selected);
    }

    xOffset = 0;
    for (i = 0; i < menuData->entries.asArray[entry].numChoices; i++) {
        if (i == menuData->entries.asArray[entry].selected) {
            color = red;
        } else {
            color = darkGray;
        }

        textSpeed = TEXT_SPEED_NO_TRANSFER;
        if (entry == ENTRY_BUTTON_MODE) {
            Text_AddPrinterWithParamsAndColor(&menuData->windows.entries,
                FONT_SYSTEM,
                menuData->entries.asArray[entry].choices[i],
                xOffset + CHOICES_X,
                displayEntry * SINGLE_ENTRY_HEIGHT,
                textSpeed,
                color,
                NULL);
            xOffset += Font_CalcStringWidth(FONT_SYSTEM, menuData->entries.asArray[entry].choices[i], 0) + 12;
        } else {
            Text_AddPrinterWithParamsAndColor(&menuData->windows.entries,
                FONT_SYSTEM,
                menuData->entries.asArray[entry].choices[i],
                i * 48 + CHOICES_X + sEntryXOffsets[entry],
                displayEntry * SINGLE_ENTRY_HEIGHT,
                textSpeed,
                color,
                NULL);
        }
    }

    Window_CopyToVRAM(&menuData->windows.asArray[1]);
}
```

## Keep the List Scrollable

The list has a fixed 14-tile-high window. `entryListOffset` changes only when the cursor moves past the last visible row. When redrawing, clear the entire pixel area before printing the new page; `Window_ClearTilemap()` alone does not clear old glyph pixels.

```diff
static void PrintVisibleEntries(OptionsMenuData *menuData)
{
    u16 i;
    u16 firstEntry = EntryListOffset(menuData);
    u16 lastEntry = firstEntry + VISIBLE_ENTRY_COUNT;
    TextColor whiteBg = TEXT_COLOR(1, 2, 15);
    String *string = String_Init(256, menuData->heapID);

+    Window_FillRectWithColor(&menuData->windows.entries,
+        PIXEL_FILL(15),
+        0,
+        0,
+        ENTRIES_WIDTH * 8,
+        ENTRIES_HEIGHT * 8);
    Window_ClearTilemap(&menuData->windows.entries);
    Window_DrawStandardFrame(&menuData->windows.entries, TRUE, STANDARD_WINDOW_BASE_TILE, 14);

    for (i = firstEntry; i < lastEntry; i++) {
        String_Clear(string);
        MessageLoader_GetString(menuData->msgLoader, sEntryLabels[i], string);
        Text_AddPrinterWithParamsAndColor(&menuData->windows.entries,
            FONT_SYSTEM,
            string,
            4,
            (i - firstEntry) * SINGLE_ENTRY_HEIGHT,
            TEXT_SPEED_NO_TRANSFER,
            whiteBg,
            NULL);
        PrintEntryChoices(menuData, i);
    }

    Window_CopyToVRAM(&menuData->windows.entries);
    String_Free(string);
}
```

The base-to-current diff also replaces the old absolute list rendering with a visible-range renderer. The complete current `PrintVisibleEntries` function is shown above; the key replaced statements are:

```diff
-    for (i = 0; i < MAX_ENTRIES; i++) {
+    for (i = firstEntry; i < lastEntry; i++) {
         String_Clear(string);
         MessageLoader_GetString(menuData->msgLoader, sEntryLabels[i], string);
         Text_AddPrinterWithParamsAndColor(&menuData->windows.entries,
             FONT_SYSTEM,
             string,
             4,
-            16 * i,
+            (i - firstEntry) * SINGLE_ENTRY_HEIGHT,
             TEXT_SPEED_NO_TRANSFER,
             whiteBg,
             NULL);
-    }
-
-    for (i = 0; i < MAX_ENTRIES; i++) {
         PrintEntryChoices(menuData, i);
     }
```

The old navigation also wrapped over seven entries. The current implementation replaces those bounds and updates the list offset only when crossing a visible boundary:

```diff
-        menuData->cursor = (menuData->cursor + 7 - 1) % 7;
+        menuData->cursor = (menuData->cursor + MAX_ENTRIES - 1) % MAX_ENTRIES;
+        if (menuData->cursor == MAX_ENTRIES - 1) {
+            menuData->entryListOffset = MAX_ENTRIES - VISIBLE_ENTRY_COUNT;
+        } else if (menuData->cursor < menuData->entryListOffset) {
+            menuData->entryListOffset = menuData->cursor;
+        }

-            -(menuData->cursor * SINGLE_ENTRY_HEIGHT + FIRST_ENTRY_OFFSET));
+            -((menuData->cursor - EntryListOffset(menuData)) * SINGLE_ENTRY_HEIGHT + FIRST_ENTRY_OFFSET));

-        menuData->cursor = (menuData->cursor + 1) % 7;
+        menuData->cursor = (menuData->cursor + 1) % MAX_ENTRIES;
+        if (menuData->cursor == 0) {
+            menuData->entryListOffset = 0;
+        } else if (menuDa
<img width="455" height="346" alt="image" src="https://github.com/user-attachments/assets/8af0927e-6c0e-4fad-82f6-a68e37155dc7" />
ta->cursor >= menuData->entryListOffset + VISIBLE_ENTRY_COUNT) {
+            menuData->entryListOffset++;
+        }

-            -(menuData->cursor * SINGLE_ENTRY_HEIGHT + FIRST_ENTRY_OFFSET));
+            -((menuData->cursor - EntryListOffset(menuData)) * SINGLE_ENTRY_HEIGHT + FIRST_ENTRY_OFFSET));
```

## Read the Saved Value Elsewhere

Inside the menu, the temporary selection is `menuData->entries.gaugeUpdate.selected`. Other files must use the saved `Options` object through `Options_GaugeUpdate()`:

```c
#include "game_options.h"
#include "save_player.h"

Options *options = SaveData_GetOptions(saveData);

if (Options_GaugeUpdate(options) == OPTIONS_GAUGE_INSTANT) {
    // Update the gauge immediately.
} else {
    // Use normal gauge behavior.
}
```

If the function already receives an `Options *`, use it directly. Do not access `menuData` from another source file; `OptionsMenuData` is private to the menu application.

<img width="455" height="346" alt="Screenshot From 2026-09-08 01-15-01" src="https://github.com/user-attachments/assets/2cf6fd6e-17d6-4525-944f-9a3bf7edd49c" />

<img width="455" height="346" alt="Screenshot From 2026-09-08 01-16-04" src="https://github.com/user-attachments/assets/ee24c98c-bb64-4d33-9265-07eae61855ac" />
