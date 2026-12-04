---
ns: DATABINDING
confidence: verified-medium
---
## DATABINDING_READ_INT

```c
// 0x7DA68AEDA8F87B28
int DATABINDING_READ_INT(int dataHandle);
```

Reads the current value of an integer data-binding entry from its handle.

### Behaviour

The handle is the unsigned 32-bit id returned when the entry was created (for example by `DatabindingAddDataIntByHash`). The handler takes the native lock, looks the id up in the game's data-binding manager and returns the stored integer. Game scripts keep the handle in a global and call this after creating the entry once.

### Edge cases observed

- An unknown or unset handle (0, 12345) returns 0 without any fault.
- Passing the handle of a container returns 0.
- Reading a bool entry that holds `true` returns 1.
- Negative values and the full int range round-trip (`-7`, `2147483647`, `-2147483648`).

### Not measured

The result for float entries, and for a bool entry holding `false`, was not observed.

## Parameters
* **dataHandle**: Handle of the integer data-binding entry to read.

## Return value
The integer stored in the entry, or 0 if the handle does not name a readable entry.

## Examples
Create an integer binding entry and read it before and after a write

```lua
local container = DatabindingAddDataContainerFromPathByHash(false, joaat('sb25_probe'))
local entry = DatabindingAddDataIntByHash(container, joaat('value'), 5)
print(DatabindingReadInt(entry))
DatabindingWriteDataInt(entry, 42)
print(DatabindingReadInt(entry))
```

## Research
```json
{
 "rva": "0x044CCE30",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x570784D782597512 (DATABINDING_READ_INT)"
}
```
