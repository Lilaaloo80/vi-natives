---
ns: PED
confidence: verified-descriptive
---
## REQUEST_META_PED_COMPONENT

```c
// 0x79066333149CF13C
int REQUEST_META_PED_COMPONENT(Entity kitHashes, BOOL loadWholeSet, BOOL loadForKit, int duration);
```

Asks the game to stream in the assets of a list of clothing and body kits, and returns the number of that request (0 when the list holds no kit).

### First argument
Despite its `Entity` type, the first argument is a script array of kit hashes, two cells wide: the address of the hashes (32-bit each) and their count. Scripts build it from a list of kit hashes; in a vi-scripting script, write the hashes into a `NativeBuffer`, put its address and the count into a second 16-byte buffer, and read that one back with `Memory.ReadEntity` to get the two cells.

### Result
The result is a request number taken from a counter shared by all requests: consecutive calls return consecutive numbers. An empty list, or a list made only of zero hashes, returns 0, and scripts treat 0 as a failed request. The request is asynchronous: nothing is loaded when the call returns, and the game keeps the request for its own script (the number is recorded against the calling script).

### Arguments
Scripts always pass 7500 as the last argument, and the first two flags come from the caller (`true, true` for the kit loading done before wearing a kit). The game clamps the last argument between two limits it keeps, which suggests a duration in milliseconds. What the two flags change exactly was only read from the code: the second flag picks one of two internal tags that is attached to each kit, the first one tags the request as a whole.

### Not observed
No native that checks the progress of this request is known, so the loading itself was not observed in a test; only the numbers returned were.

## Parameters
* **kitHashes**: Script array of kit hashes to load: the address of the 32-bit hashes and their count, two cells in total.
* **loadWholeSet**: Flag read from the code: it tags the request as a whole. Scripts pass `true` when they load a kit before wearing it.
* **loadForKit**: Flag read from the code: it selects the internal tag attached to each kit of the list. Scripts pass `true` when they load a kit before wearing it.
* **duration**: Likely how long the request is kept, in milliseconds. Scripts always pass 7500; the game clamps it between two limits.

## Return value
The request number (0, 1, 2... taken from a shared counter), or 0 when the list holds no kit hash.

## Examples
Request the assets of one kit

```lua
local kits = NativeBuffer(8)
kits:WriteInt(0, 0x144E6EE3)
local list = NativeBuffer(16)
list:WriteInt64(0, kits.address)
list:WriteInt(8, 1)
local request = RequestMetaPedComponent(Memory.ReadEntity(list), true, true, 7500)
print(('Request id %d'):format(request))
```

## Research
```json
{
 "rva": "0x03CD5F60",
 "calls": 3,
 "arg_cells": 5,
 "return_cells": 1
}
```
