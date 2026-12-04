---
ns: EVENT
confidence: verified-medium
---
## _DOES_SHOCKING_EVENT_EXIST

```c
// 0xAC2DB18EE255D205
BOOL _DOES_SHOCKING_EVENT_EXIST(int eventId);
```

Tells whether the shocking event with the given id is still alive.

### Notes
- The id comes from `CreateShockingEvent` or `AddShockingEventForEntity`. Scripts call this before `RemoveShockingEvent` and reset their stored id to 0 afterwards.
- Code: the handler walks the game's shocking event list and looks for a live entry (flag 2 set) whose id matches; an extra check on a per-entry byte must also pass, and its meaning was not worked out.
- Returns false once the event has been removed with `RemoveShockingEvent`.
- Only ids returned by `CreateShockingEvent` were tested; ids from `AddShockingEventForEntity` and events that expire on their own were not.

## Parameters
* **eventId**: Id of the shocking event, as returned by CreateShockingEvent.

## Return value
true if the event exists, false otherwise.

## Examples
Check an event before and after removing it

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
```

## Research
```json
{
 "rva": "0x03C07870",
 "calls": 50,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(id) -> 143c34e50 walks the event list DAT_14a951458 (+0x24c index, +0x28c count) for an entry with flag 2 and id +0x10c; scripts call it before REMOVE_SHOCKING_EVENT(id) on ids from ADD_SHOCKING_EVENT_FOR_ENTITY. Between DOES_PARTICLE_FX_LOOPED_EXIST and DOES_THREAD_*"
}
```
