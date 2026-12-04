---
ns: EVENT
confidence: verified-medium
---
## REMOVE_SHOCKING_EVENT

```c
// 0xAC5CBAA61744C33D
BOOL REMOVE_SHOCKING_EVENT(ScrHandle eventId);
```

Removes the shocking event with the given id and returns whether one was removed.

### Notes
- The id comes from `CreateShockingEvent` or `AddShockingEventForEntity`. Scripts usually reset their stored id to 0 after the call; some call it only when `DoesShockingEventExist` is true, others call it with a stored id directly.
- Removing an id that is already gone returns false and does nothing.
- Code: the handler walks the game's shocking event list for a live entry (flag 2 set) with a matching id, and removes it. An extra check on a per-entry byte must also pass, and its meaning was not worked out.
- Only events made with `CreateShockingEvent` were tested; ids from `AddShockingEventForEntity` and events that expire on their own were not.

## Parameters
* **eventId**: Id of the shocking event to remove.

## Return value
true if the event was found and removed, false if there was no such event.

## Examples
Create an event and remove it again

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
local existsBefore = DoesShockingEventExist(eventId)
local removed = RemoveShockingEvent(eventId)
local existsAfter = DoesShockingEventExist(eventId)
local removedAgain = RemoveShockingEvent(eventId)
```

## Research
```json
{
 "rva": "0x03C11630",
 "calls": 344,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xE8BB3CC253A34559 (REMOVE_SHOCKING_EVENT)"
}
```
