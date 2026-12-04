---
ns: EVENT
confidence: verified-medium
---
## _CREATE_SHOCKING_EVENT

```c
// 0xC465D7B835ECEA3C
ScrHandle _CREATE_SHOCKING_EVENT(Any* params);
```

Creates a shocking event from a parameter block and returns its id, or 0 if the event could not be created. The id can be passed to DoesShockingEventExist and RemoveShockingEvent.

### Parameter block
The argument is a pointer to a block of about 0x94 bytes (scripts use a 20-cell local). Scripts fill it with a helper that sets these defaults, then override a few fields; the offsets below are the ones the handler reads:

| Offset | Meaning |
|---|---|
| 0x00 | event type id (scripts pass values such as 135 and 137); if the game has no event type for it, the call returns 0 |
| 0x04 | 16-byte entity handle the event comes from (scripts write a ped here) |
| 0x14 | 16-byte second entity handle |
| 0x30 | world position (4 floats) |
| 0x40 | offset (4 floats), added to the position |
| 0x50 to 0x70, 0x90 | floats, -1.0 by default |
| 0x74 | float, 180.0 by default |
| 0x78, 0x7C | ints, -1 by default |
| 0x80 to 0x86 | small flag bytes, 0 by default |

The handler also reads 8 bytes at 0x88. The fields' meanings other than the first rows were not worked out.

### Code reading, not observed
When an entity is given and the position at 0x30 is all zero, the handler takes the entity's position instead and adds the 0x40 offset. The test below passed no entity and a zero position, so the event was created at the world origin, far from any ped.

### Observed
With type 137 and the script defaults, the call returned a positive id and `DoesShockingEventExist` was true for it until `RemoveShockingEvent` was called. Whether nearby peds react to a given event type was not tested.

## Parameters
* **params**: Pointer to the event parameter block (type id at offset 0, entities at 0x04 and 0x14, position at 0x30, see details).

## Return value
The id of the new shocking event, or 0 if it could not be created.

## Examples
Create a shocking event of type 137 from the default parameters

```lua
local params = NativeBuffer(160)
params:WriteInt(0x00, 137)
for _, offset in ipairs({0x50, 0x54, 0x58, 0x5C, 0x60, 0x64, 0x68, 0x6C, 0x70, 0x90}) do
    params:WriteFloat(offset, -1.0)
end
params:WriteFloat(0x74, 180.0)
params:WriteInt(0x78, -1)
params:WriteInt(0x7C, -1)
local eventId = CreateShockingEvent(params)
```

## Research
```json
{
 "rva": "0x03C06CA0",
 "calls": 286,
 "arg_cells": 1,
 "return_cells": 1
}
```
