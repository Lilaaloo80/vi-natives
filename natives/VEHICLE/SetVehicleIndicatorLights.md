---
ns: VEHICLE
confidence: verified-medium
---
## SET_VEHICLE_INDICATOR_LIGHTS

```c
// 0x1561A233A564614A
void SET_VEHICLE_INDICATOR_LIGHTS(Vehicle vehicle, int turnSignal, BOOL toggle);
```

Turns one turn signal of a vehicle on or off.

`turnSignal` 0 is the left signal and 1 the right one. This is the reverse of GTA V, where 0 is the right signal.

Tested in the game (build 1.0.2.1) on the vehicle the player drives: index 0 lit the left signal and index 1 the right one.

Shipped scripts call it with (1, 1) and (0, 0) most often. Some turn both signals on together, as hazard lights.

## Parameters
* **vehicle**: The vehicle.
* **turnSignal**: 0 for the left signal, 1 for the right one.
* **toggle**: true turns the signal on, false turns it off.

## Examples
Turn on the hazard lights of the player's vehicle

```lua
local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
SetVehicleIndicatorLights(vehicle, 0, true)
SetVehicleIndicatorLights(vehicle, 1, true)
```

## Research
```json
{
 "rva": "0x04A938A0",
 "calls": 33,
 "arg_cells": 4,
 "return_cells": 0
}
```
