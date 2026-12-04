---
ns: TASK
confidence: verified-medium
---
## GET_SCRIPT_TASK_STATUS

```c
// 0x79CD772A880E4147
int GET_SCRIPT_TASK_STATUS(Ped ped, Hash taskNumber, BOOL unused);
```

Returns the state of a script-issued task on a ped, looked up by the script task number: 0 queued, 1 performing, 8 finished, 7 when the ped has no such task.

### Task numbers
The second parameter is the engine's script task number, not a hash. Scripts pair it with the task they issued: 188 is TASK_TURN_PED_TO_FACE_ENTITY (verified in game), 141 is TASK_PERFORM_SEQUENCE and 0 matches any task (from script usage, not tested here). The handler first maps the number through a small table (125 becomes 126, every other number is unchanged).

### Status values
- 7: the ped has no such task (never issued, cleared, or already collected after finishing).
- 0: the task is queued and has not started yet.
- 1: the task is performing.
- 8: the task finished; this value lasts only a few frames (about 120 ms in one run) before the status goes back to 7, so poll every frame to catch it.
- Scripts test `status == 0 || status == 1` for 'still busy' and treat anything else as free to re-issue.
- Other values (2, 3, 9, 10) appear in scripts and in the vehicle twin; they were not produced in these runs. A sweep of numbers 0-260 on an idle player returned 3 for numbers 0 and 1 and 7 for the rest, so 3 is not 'absent'.

### Notes
The third parameter is a BOOL scripts always pass as false; the handler never reads it. Scripts guard the call with a 'is the ped active' check first. A task number that belongs to a task of the entity's own sub-object (for example 204) goes through a different path.

## Parameters
* **ped**: The ped whose script tasks are inspected.
* **taskNumber**: Script task number to look up, such as 188 for TASK_TURN_PED_TO_FACE_ENTITY or 141 for TASK_PERFORM_SEQUENCE; 0 matches any task.
* **unused**: Ignored by the native; scripts pass false.

## Return value
The task's status: 0 queued, 1 performing, 8 finished, 7 when the ped has no such task.

## Examples
Wait for a turn task to finish

```lua
local ped = PlayerPedId()
local vehicle = GetClosestVehicle(GetEntityCoords(ped, false), 60.0, 0, 70)
local idle = GetScriptTaskStatus(ped, 188, false)
TaskTurnPedToFaceEntity(ped, vehicle, 2000, -1.0, -1.0, -1.0)
local started = GetGameTimer()
local firstStatus = GetScriptTaskStatus(ped, 188, false)
local seen = {}
local status = firstStatus
repeat
    seen[status] = true
    Wait(0)
    status = GetScriptTaskStatus(ped, 188, false)
until status == 7 or GetGameTimer() - started > 5000
print(('idle %d, right after issuing %d, performing %s, finished %s, gone after %d ms'):format(idle, firstStatus, tostring(seen[1] == true), tostring(seen[8] == true), GetGameTimer() - started))
```

## Research
```json
{
 "rva": "0x044BF470",
 "calls": 5810,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x77F1BEB8863288D5 (GET_SCRIPT_TASK_STATUS)"
}
```
