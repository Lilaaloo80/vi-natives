---
ns: LAW
confidence: corroborated
---
## REPORT_CRIME

```c
// 0xF787567009FC7988
void REPORT_CRIME(int crimeReport);
```

Reports a crime to the law system from a script crime-report object holding the crime type, the perpetrator, the location and some flags.

### Argument
The argument is a pointer to the game's script crime-report object (a script class with fields at fixed offsets), not an integer. The scripts read set, among others: `f_28` the crime hash (for example `Hash("crime_theft_vehicle")`), `f_2C` the perpetrator entity (the player ped in the calls read), `f_18` the world position, `f_8C = -1`, and boolean flags at `f_92`, `f_97`, `f_9A`, `f_9D`, `f_9F`. The meaning of most flags is not known.

### What the game does
The handler takes the native lock and builds a report from the object (0x145BB2D70); the code after that was not followed completely. It resolves the perpetrator handle in the entity pool and does nothing when it does not resolve. A script call site reads the player's wanted level right after the call, which suggests that the report can raise it; this was not observed.

### Why it is unsafe to call from Lua
A test call with a `NativeBuffer` laid out like the script object faulted inside the report builder: an aligned 16-byte load (`VMOVAPS` of the position at object offset 0x18, game+0x5BB2ED8) hit a misaligned address. The fault was caught and the game kept running, but the object has to be built by the game's own script runtime with its layout and alignment, which a `NativeBuffer` does not reliably reproduce. After a fault the native is not run again, so no working call was observed.

### Not known
The exact effect (wanted level, police response, witnesses) was not observed, and neither was the object layout beyond the fields above.

## Parameters
* **crimeReport**: Pointer to a script crime-report object: f_28 crime hash, f_2C perpetrator entity, f_18 position, f_8C (-1 in every script call read) and several flag bytes. Layout and alignment come from the game's script runtime.

## Research
```json
{
 "rva": "0x03E8F370",
 "calls": 390,
 "arg_cells": 1,
 "return_cells": 0
}
```
