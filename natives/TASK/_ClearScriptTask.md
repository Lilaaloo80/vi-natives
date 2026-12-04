---
ns: TASK
confidence: verified-medium
---
## _CLEAR_SCRIPT_TASK

```c
// 0xA270090D76B26A72
void _CLEAR_SCRIPT_TASK(Ped ped, int taskNumber, BOOL force);
```

Aborts one specific script-issued task on a ped, looked up by script task number, leaving the ped's other tasks alone.

### Behaviour
The task number is the same one GET_SCRIPT_TASK_STATUS takes (188 is TASK_TURN_PED_TO_FACE_ENTITY, 141 TASK_PERFORM_SEQUENCE). The native maps the number, finds that task on the ped and aborts it; the task's status then reads 7 (no such task) on the next poll. Clearing a number the ped is not running does nothing, and does not affect a different running task (clearing 141 left the 188 task performing).

### Third parameter
The boolean is passed to the task's own 'can abort' check. Scripts pass true in about 98% of calls. In the game, the turn task was cleared both with true and with false, so the difference was not observed; its exact meaning (probably forcing the abort) is not proven.

### Notes
The handler tries the abort at the task's first priority slot, and only if that does not apply, the next. Nothing happens if the ped has no matching task.

## Parameters
* **ped**: The ped whose script task is aborted.
* **taskNumber**: Script task number of the task to abort, as in GET_SCRIPT_TASK_STATUS (for example 188 for TASK_TURN_PED_TO_FACE_ENTITY).
* **force**: Passed to the task's abort check; scripts nearly always pass true. A turn task was aborted with both true and false.

## Examples
Cancel a turn task before it ends

```lua
local ped = PlayerPedId()
local vehicle = GetClosestVehicle(GetEntityCoords(ped, false), 60.0, 0, 70)
TaskTurnPedToFaceEntity(ped, vehicle, 8000, -1.0, -1.0, -1.0)
Wait(500)
local running = GetScriptTaskStatus(ped, 188, false)
ClearScriptTask(ped, 188, true)
Wait(100)
local status = GetScriptTaskStatus(ped, 188, false)
print(('turn task: %d before the clear, %d after'):format(running, status))
```

## Research
```json
{
 "rva": "0x044BD690",
 "calls": 614,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "FUN_1444f7310(ped, taskType, bool): FUN_1444d1860 maps the script task number, FUN_141f7d210 finds that task on the ped, FUN_1444f73b0 aborts it at priority 0 then 1; called with the same numbers given to GET_SCRIPT_TASK_STATUS (78, 141, 199, 209); the only verb-first form between CLEAR_PED_TASKS and CLEAR_SEQUENCE_TASK"
}
```
