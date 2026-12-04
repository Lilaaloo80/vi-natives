---
ns: DECORATOR
confidence: verified-high
---
## DECOR_SET_INT

```c
// 0xAD59F6F01770B280
BOOL DECOR_SET_INT(Entity entity, int key, int value);
```

Stores an integer value under a decorator key on an entity, so it can be read back later with DECOR_GET_INT.

### Key registration
The key is a joaat hash of a decorator name. Only keys that a game script has registered as an integer decorator (type 3, see `DECOR_IS_REGISTERED_AS_TYPE`) actually store anything. Setting an unregistered key still returns true, but `DECOR_EXIST_ON` stays false and `DECOR_GET_INT` returns 0, so the result cannot be used to tell whether the value was kept.

### Return value
The handler returns true as soon as the entity handle resolves to a live entity, and false otherwise (entity 0 returned false). It does not report whether the key was registered or the value stored.

### Behaviour
Each entity has its own decorator list: the same key holds independent values on a ped and on a vehicle. Setting again overwrites the previous value. The full 32-bit range was kept (negative values and 2147483647 read back unchanged). `DECOR_REMOVE` clears the value. Not checked: other entity types such as objects, how long the value lives when the entity is deleted, networked synchronisation, and values outside the 32-bit range.

## Parameters
* **entity**: The entity the value is attached to (tested with a ped and a vehicle).
* **key**: Joaat hash of the registered decorator name. Scripts pass hashed constants such as 0x45EEBD7D.
* **value**: The integer to store under the key.

## Return value
True if the entity exists, false if the handle is invalid (for example entity 0). True does not prove the value was stored: unregistered keys return true but store nothing.

## Examples
Tag the player ped with a value and read it back

```lua
local ped = PlayerPedId()
local key = 0x45EEBD7D
local stored = DecorSetInt(ped, key, 42)
print(stored, DecorGetInt(ped, key))
```

## Research
```json
{
 "rva": "0x03CDA220",
 "calls": 19034,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xE88F4D7F52A6090F (DECOR_SET_INT)"
}
```
