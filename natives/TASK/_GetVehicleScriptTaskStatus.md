---
ns: TASK
confidence: verified-descriptive
---
## _GET_VEHICLE_SCRIPT_TASK_STATUS

```c
// 0x4A9663B789EF56CA
Hash _GET_VEHICLE_SCRIPT_TASK_STATUS(Vehicle vehicle, int taskNumber, BOOL unused);
```

Returns the state of a script-issued vehicle task (such as a drive-to-point order given to the vehicle itself), looked up by script task number: 7 when the vehicle has no such task, 1 while it is performing.

### Task numbers
It is the vehicle twin of GET_SCRIPT_TASK_STATUS and takes the same script task numbers. 206 is the task set by _TASK_VEHICLE_DRIVE_TO_POINT_2 (verified in game: it read 1 right after issuing and 209 stayed 7). From script usage, 205 pairs with TASK_VEHICLE_DRIVE_TO_DESTINATION and TASK_ENTER_VEHICLE, 209 with the waypoint-recording tasks (_TASK_VEHICLE_FOLLOW_WAYPOINT_RECORDING_NO_DRIVER, TASK_VEHICLE_FOLLOW_WAYPOINT_RECORDING). Those numbers were not tested.

### Status values
- 7: the vehicle has no such task.
- 1: the task is performing. Scripts treat 0 and 1 as 'still busy', 2, 9 and 10 as ending states (for example `!= 10 && != 2 && != 9` for 205 and `case 9 / case 10` for 209), and 8 as finished like in the ped version. Only 7 and 1 were produced in the runs.

### Caveats
The third parameter is a BOOL that the handler never reads (scripts pass 0 or 1 for the same call). On an empty vehicle with no driver the task stayed at 1 for the whole observation (5 s) while the vehicle did not move, and it could not be removed afterwards with _CLEAR_VEHICLE_TASKS_IMMEDIATELY, _CLEAR_SCRIPT_TASK (true or false) or by re-issuing the task; it kept reading 1. How scripts end such a task on a vehicle was not found, so test this on a vehicle that can be discarded.

## Parameters
* **vehicle**: The vehicle whose script tasks are inspected.
* **taskNumber**: Script task number to look up, such as 206 for _TASK_VEHICLE_DRIVE_TO_POINT_2.
* **unused**: Ignored by the native; scripts pass 0 or 1.

## Return value
The task's status: 7 when the vehicle has no such task, 1 while it is performing; scripts also treat 0 as queued, and 2, 9 and 10 as ended.

## Examples
Check that a drive-to-point order is active

```lua
local ped = PlayerPedId()
local vehicle = GetClosestVehicle(GetEntityCoords(ped, false), 60.0, 0, 70)
local noTask = GetVehicleScriptTaskStatus(vehicle, 209, false)
local target = GetOffsetFromEntityInWorldCoords(vehicle, 0.0, 5.0, 0.0)
TaskVehicleDriveToPoint2(vehicle, target, 3.0, 1.0, 0)
Wait(200)
local driving = GetVehicleScriptTaskStatus(vehicle, 206, false)
print(('task 209: %d, task 206 after TaskVehicleDriveToPoint2: %d'):format(noTask, driving))
```

## Research
```json
{
 "rva": "0x044BF750",
 "calls": 61,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "FUN_1444f4dc0(vehicle, taskNumber): FUN_1444d1860 maps the GET_SCRIPT_TASK_STATUS numbers, FUN_141246980 finds it on the vehicle (FUN_140d35050), FUN_140be4f10 returns the status, 7 when absent; scripts test ==1 / !=8 with task 209; vehicle twin of GET_SCRIPT_TASK_STATUS beside _IS_VEHICLE_RUNNING_SCRIPT_TASK; sorts GET_TASK_COMBAT_READY_TO_SHOOT < it < HAS_*"
}
```
