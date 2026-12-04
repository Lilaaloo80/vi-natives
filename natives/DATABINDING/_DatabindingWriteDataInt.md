---
ns: DATABINDING
confidence: verified-medium
---
## _DATABINDING_WRITE_DATA_INT

```c
// 0xC8994726CCA3C094
void _DATABINDING_WRITE_DATA_INT(int dataHandle, int value);
```

Sets the integer value of an integer data-binding entry identified by its handle.

### Behaviour

The first argument is the 32-bit handle of an entry created with `DatabindingAddDataIntByHash`; the second is the new value. Game scripts keep the handles in globals and write to them whenever the bound value changes, after checking that the bindings were created (`scriptbase.cs:11579`). Writing again simply overwrites the value.

### Edge cases observed

- The full signed int range is stored unchanged (`-7`, `2147483647`, `-2147483648`, `0`), as read back by `DatabindingReadInt`.
- Writing to an unknown handle (12345) does nothing and does not fault.
- Writing an int to a bool entry does not fail: the entry follows the value as a truth value (0 made a `true` bool read 0 / `false`; 77 left it at 1 / `true`).

### Not measured

Behaviour on float entries, and whether bound UI widgets are notified of the change, were not observed.

## Parameters
* **dataHandle**: Handle of the data-binding entry to write.
* **value**: New integer value of the entry.

## Examples
Create an integer binding entry and overwrite its value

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
 "rva": "0x044CE6A0",
 "calls": 62,
 "arg_cells": 2,
 "return_cells": 0
}
```
