File: src/main.c — NitroMain()

What was removed: a double VBlank wait in the main game loop:

- if (!gSystem.frameCounter) {
-     OS_WaitIrq(TRUE, OS_IE_V_BLANK);
-     gSystem.vblankCounter++;
- }

Why it worked: 
  Every loop iteration was waiting on two VBlanks — one inside that block and one at the bottom of the loop. At ~60 VBlanks/sec, that capped game logic to 30 updates per second. Deleting the extra wait makes each iteration sync to a single VBlank, so the game logic now runs at the full 60 FPS.