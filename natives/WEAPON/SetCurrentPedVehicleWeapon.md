---
ns: WEAPON
confidence: corroborated
---
## SET_CURRENT_PED_VEHICLE_WEAPON

```c
// 0x3D3C62558A3AA67C
BOOL SET_CURRENT_PED_VEHICLE_WEAPON(Ped ped, Hash weaponHash);
```

Selects the weapon a ped uses from its vehicle (searchlight, mounted guns, rockets), by weapon hash. Returns false when the ped has no such vehicle weapon.

### What was observed
A positive case could not be reproduced here: the only vehicle available is an ordinary parked car with no vehicle weapons. With the player on foot, and with the player sitting in that car, the call returned false for the three hashes scripts pass (0x9F8BDBF9, 0x5AAE9333, 0x0555971D), and `GET_CURRENT_PED_VEHICLE_WEAPON` kept returning false with a hash of 0. Entity 0 also returned false. No fault or side effect was seen.

### How scripts use it
Scripts call it right after seating a ped in a vehicle that carries weapons (a helicopter, `airportheistfinale.cs:12180`), or after reading the current vehicle weapon and finding it differs from the wanted one (`billionairefinale.cs:705`, searchlight 0x9F8BDBF9, then enabling the searchlight with `SET_VEHICLE_SEARCHLIGHT`). `billionairepenthouse.cs` calls it with 0x5AAE9333 in the same read-then-set pattern. The three hashes above account for most of the sampled calls.

### Handler
The handler (0x144A8EB60) resolves the ped, passes the weapon hash to 0x144AA3250, which returns false when the ped pointer is null and otherwise jumps to the ped's own vehicle-weapon selection (0x14255A9E0, not followed). The result is that function's boolean. It does not read the current game script.

### Unknown
What the true case does to the vehicle weapon in use, and whether the hash must be one of the vehicle's own weapons or any weapon the vehicle model defines, is not shown by any run here.

## Parameters
* **ped**: The ped, normally the driver or a seated crew member of the vehicle whose weapon is selected.
* **weaponHash**: Hash of the vehicle weapon to select; scripts pass 0x9F8BDBF9 (searchlight), 0x5AAE9333, 0x0555971D, 0x59AF43D5 and 0x85E41350.

## Return value
True if the weapon was selected, false otherwise (ped not in a vehicle that has it, or invalid ped). Only the false case was observed.

## Research
```json
{
 "rva": "0x04A8EB60",
 "calls": 103,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x75C55983C2C39DAA (SET_CURRENT_PED_VEHICLE_WEAPON)"
}
```
