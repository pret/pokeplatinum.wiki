Open `src/battle/battle_display.c` and modify both functions `static void Task_UpdateHPGauge(SysTask *task, void *data)` and `static void Task_UpdateExpGauge(SysTask *task, void *data)`.

`Task_UpdateHPGauge`:

```diff
static void Task_UpdateHPGauge(SysTask *task, void *data)
{
    HealthBox *healthbox = data;
-   int result;

    switch (healthbox->state) {
    case 0:
        HealthBox_CalcHP(healthbox, healthbox->damage);
        healthbox->state++;
    case 1:
-        result = Healthbox_DrawHPBar(healthbox);

-       if (result == -1) {
-           healthbox->state++;
-       }
        
+       while(Healthbox_DrawHPBar(healthbox) != -1);

+       healthbox->state++;
        break;
    default:
        BattleController_EmitClearCommand(healthbox->battleSys, healthbox->battler, healthbox->command);
        healthbox->task_10 = NULL;
        SysTask_Done(task);
        return;
    }
}
```

***

`Task_UpdateExpGauge`:
```diff
static void Task_UpdateExpGauge(SysTask *task, void *data)
{
    HealthBox *healthbox = data;
-   int result;

    switch (healthbox->state) {
    case 0:
        healthbox->expSoundTimer = 0;
        Sound_PlayEffect(SEQ_SE_DP_EXP_sseq);
        HealthBox_CalcExp(healthbox, healthbox->expReward);
        healthbox->state++;
    case 1:
        if (healthbox->expSoundTimer < 8) {
            healthbox->expSoundTimer++;
        }

-       result = Healthbox_DrawExpBar(healthbox);

-       if (result == -1) {
-           if (healthbox->expSoundTimer >= 8) {
-               Sound_StopEffect(SEQ_SE_DP_EXP_sseq, 0);
-               healthbox->state = 100;
-           } else {
-               healthbox->state++;
-           }
-       }

+       while(Healthbox_DrawExpBar(healthbox) != -1);
+       Sound_StopEffect(SEQ_SE_DP_EXP_sseq, 0);
+       healthbox->state = 100;

        break;
-   case 2:
-       healthbox->expSoundTimer++;
-
-       if (healthbox->expSoundTimer >= 8) {
-           Sound_StopEffect(SEQ_SE_DP_EXP_sseq, 0);
-           healthbox->state = 100;
-       }
-       break;
    default:
        BattleController_EmitClearCommand(healthbox->battleSys, healthbox->battler, healthbox->command);
        healthbox->task_10 = NULL;
        SysTask_Done(task);
        break;
    }
}
```