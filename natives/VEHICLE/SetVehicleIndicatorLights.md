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

`turnSignal` 0 is the right signal and 1 the left one, as in GTA V.

The vehicle shows one signal at a time. A second call replaces the first, so two calls in a row do not give hazard lights.

Tested in the game (build 1.0.2.1) on the vehicle the player drives:
- (1, true) then (0, true) lit only the right signal.
- (0, true) then (1, true) lit only the left signal.

Shipped scripts call it with (1, 1) and (0, 0) most often.

## Parameters
* **vehicle**: The vehicle.
* **turnSignal**: 0 for the right signal, 1 for the left one.
* **toggle**: true turns the signal on, false turns it off.

## Examples
Turn on the left turn signal of the player's vehicle

```lua
local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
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
