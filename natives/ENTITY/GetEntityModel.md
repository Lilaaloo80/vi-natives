---
ns: ENTITY
confidence: verified-medium
---
## GET_ENTITY_MODEL

```c
// 0x6DEF2C9A2589560C
Hash GET_ENTITY_MODEL(Entity entity);
```

Returns the model hash of an entity (ped, vehicle or object), or 0 for the null entity.

### Notes

The game's model hash is 64 bits wide: scripts compare the result with constants such as `0x6B13B6B43F959856` (`GET_ENTITY_MODEL(PLAYER_PED_ID()) == 0x6B13B6B43F959856`). The handler stores a full 64-bit value, but in Lua the native is declared `unsigned int` and the result arrives as its low 32 bits only (`0x3F959856` for that ped). Compare it with low halves taken from the scripts' constants, not with `joaat` of a model name: `joaat('player_lucia')` and `joaat('ganado')` are different numbers.

A handle that does not resolve to an entity, and the null entity (what `nil` passes), give 0.

### Uncertain

Which model name each hash stands for was not established (the hashes are not the `joaat` of the model names). The value observed for the nearby vehicle, `0xB8A9CFAD`, matches the low half of the script constant `0x65A46D35B8A9CFAD`; that constant was not tied to a vehicle name. A handle to a deleted entity was not run.

## Parameters
* **entity**: The entity to read the model of: a ped, vehicle or object, or nil for the null entity.

## Return value
The entity's model hash (its low 32 bits in Lua), or 0 when the entity is null.

## Examples
Read the models of the player and a nearby vehicle

```lua
local ped = PlayerPedId()
local coords = GetEntityCoords(ped, false)
local vehicle = GetClosestVehicle(coords, 60.0, 0, 70)
local pedModel = GetEntityModel(ped)
local vehicleModel = GetEntityModel(vehicle)
print(('Player model: 0x%08X'):format(pedModel))
print(('Vehicle model: 0x%08X'):format(vehicleModel))
if GetEntityModel(nil) == 0 then
    print('The null entity has no model')
end
```

## Research
```json
{
 "rva": "0x03C0A460",
 "calls": 3265,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xDA76A9F39210D365 (GET_ENTITY_MODEL)"
}
```
