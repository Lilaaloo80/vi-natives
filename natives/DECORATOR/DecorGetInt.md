---
ns: DECORATOR
confidence: verified-high
---
## DECOR_GET_INT

```c
// 0x889D0264BB249D8D
int DECOR_GET_INT(Entity entity, int key);
```

Reads the integer stored under a decorator key on an entity, or 0 when there is none.

### Missing values
The result is 0 in every case where nothing is stored: the key was never set on that entity, it was removed with `DECOR_REMOVE`, the key is not registered as an integer decorator, or the entity handle is 0. A stored 0 cannot be told apart from an absent value; call `DECOR_EXIST_ON` to distinguish them.

### Values
The full signed 32-bit range read back unchanged (-5, 42, 2147483647 were set with `DECOR_SET_INT`). Not checked: reading a key that was stored with another decorator type (bool, float, string).

## Parameters
* **entity**: The entity to read the decorator from.
* **key**: Joaat hash of the decorator name, as passed to DECOR_SET_INT.

## Return value
The stored integer, or 0 if the entity has no value under this key.

## Examples
Read a decorator before and after setting it

```lua
local ped = PlayerPedId()
local key = 0x45EEBD7D
local before = DecorGetInt(ped, key)
DecorSetInt(ped, key, -5)
local value = DecorGetInt(ped, key)
print(before, value)
```

## Research
```json
{
 "rva": "0x03CDA430",
 "calls": 11945,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x44DB62727762FD9B (DECOR_GET_INT)"
}
```
