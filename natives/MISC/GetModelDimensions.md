---
ns: MISC
confidence: verified-medium
---
## GET_MODEL_DIMENSIONS

```c
// 0x2FAB58182347222A
void GET_MODEL_DIMENSIONS(Hash model, Vector3* minimum, Vector3* maximum);
```

Gives the bounding box of a model: the lowest and the highest corner, relative to the model's origin.

Both out buffers must be 16-byte aligned. The handler takes a lock and then copies each corner with an aligned 16-byte store (`vmovaps`). An unaligned buffer faults inside the lock. The lock is never released, so the game hangs, and its hang watchdog ends the process about 20 s later.

```cpp
alignas(16) float lo[4] = {}, hi[4] = {};
GET_MODEL_DIMENSIONS(model, &lo, &hi);
float length = hi[1] - lo[1];
```

The handler at 0x143E867B0 takes the lock, calls 0x1420A1740 (model, minimum, maximum) and unlocks. 0x1420A1740 looks up the model with 0x1400BF810 and writes both corners with `vmovaps`.

Tested in the game: with aligned buffers the call works on the models of vehicles already in the world. The same calls with unaligned buffers hung the game every time.

Asking about a model that has just been requested for a spawn crashed the game in 2 of 4 tries. Ask only about models that are loaded.

## Parameters
* **model**: The model. Pass the full 64-bit model key.
* **minimum**: Receives the lowest corner (x, y, z, padding). 16 bytes, 16-byte aligned.
* **maximum**: Receives the highest corner (x, y, z, padding). 16 bytes, 16-byte aligned.

## Research
```json
{
 "rva": "0x03E867B0",
 "calls": 777,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xDCB8DDD5D054A7E7 (GET_MODEL_DIMENSIONS)"
}
```
