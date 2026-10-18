# Pokémon Platinum originally locks game logic to **30 FPS**. This change unlocks it to run at **60 FPS**.
*Author: Eaas*

## File Changed

`src/main.c` — `NitroMain()`

## What Changed

The main game loop was waiting on VBlank **twice** per iteration: once inside this block, and once at the bottom of the loop.

This block was **removed**:

```diff
         RunApplication();
         SysTaskManager_ExecuteTasks(gSystem.mainTaskMgr);
         SysTaskManager_ExecuteTasks(gSystem.printTaskMgr);
-
-        if (!gSystem.frameCounter) {
-            OS_WaitIrq(TRUE, OS_IE_V_BLANK);
-            gSystem.vblankCounter++;
-        }
     }
```

## Why It Works
The Nintendo DS refreshes at ~60 VBlanks per second. Because each loop iteration consumed two VBlanks, game logic only ran 30 times per second.
With the extra wait removed, every iteration syncs to a single VBlank — so game logic now runs at the full 60 FPS.

## Notes
- Screen fades and animations tuned to the old 30 FPS loop now play twice as fast (same behavior as the binary hex patch).
- RNG seeds and timers based on gSystem.vblankCounter are unaffected — its rate stays at ~60/sec.