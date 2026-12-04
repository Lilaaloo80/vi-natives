---
ns: LAW
confidence: rage.tools exe-ghidra-medium
---
## _MAKE_PED_REPORT_CRIME

```c
// 0x9D19D207FE70CF28
BOOL _MAKE_PED_REPORT_CRIME(Ped witness, Any* crimeReport);
```

Makes a witness ped report the crime described by a script crime-report object; returns false when the ped cannot report.

### Parameters
The first argument is the witness ped. The second is a pointer to the same script crime-report object that `ReportCrime` takes (fields at `f_18` position, `f_28` crime hash, `f_2C` perpetrator entity, `f_3C` another ped, `f_8C` -1, flags at `f_92` and others). The scripts read pass the player ped as perpetrator and a world ped as witness.

### What the game does
The handler resolves the witness ped; with the null entity it returns false at once and does not read the object. For a real ped it finds a component of the ped, copies flag bytes from the object into it (`f_92`, `f_94`, `f_95`, `f_9E`), then uses the ped's reporter (a pointer at +0x40 of that component) and returns the result of a call through it; a ped without a reporter returns false.

### Scripts
One script reports a crime this way and, when it returns true, marks a witness flag; when it returns false it counts the failed attempts (0x1E17F5A3.cs:1304-1310). Another reports a vehicle-theft crime through a tagged ped and then stores a timer on that ped (0x9D877D9E.cs:12384).

### Not tested
A call with a real witness was not run: the object has to be built by the game's script runtime with its alignment (a misaligned test object made `ReportCrime` fault) and reporting a crime on the player in a shared game could start a police response. The effect on the law system and the exact meaning of the return value for a real ped are therefore from the code and the scripts only.

## Parameters
* **witness**: The ped that reports the crime. The null entity makes the native return false immediately.
* **crimeReport**: Pointer to a script crime-report object (crime hash at f_28, perpetrator entity at f_2C, position at f_18, flags at f_92, f_94, f_95, f_9E).

## Return value
True if the witness ped could report the crime, false otherwise (null ped, or a ped without a reporter).

## Research
```json
{
 "rva": "0x03E8E5D0",
 "calls": 79,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Resolves the ped's perschar, copies flags from the struct (+0x94/+0x95/+0x9e), then hands the event to the ped's +0x40 object. Scripts fill a crime struct (f_28 crime hash e.g. crime_theft_vehicle, f_2C PLAYER_PED_ID, f_3C the ped, f_18 coords).",
 "estimate": "LAW::_MAKE_PED_REPORT_CRIME",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: (witnessPed, crimeReport) -> bool: scripts fill type_6D86B68876FC2543 (f_2C PLAYER_PED_ID, f_3C ped, f_18 coords, f_28 0x3EBA7A37) and pass the witness ped; callee 143e9a5c0 not followed into the law system; sorts after LOG10, before NUM_CRIMES_SUPPRESSED"
}
```
