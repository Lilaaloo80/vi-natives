---
ns: PED
confidence: rage.tools listing-guess
---
## _SET_PED_RAGDOLL_BONE_SCALE

```c
// 0x703C39E53E856B33
void _SET_PED_RAGDOLL_BONE_SCALE(Ped ped, int boneTag, Vector3 scale);
```

Stores a scale vector for one bone of a ped's skeleton, in the ped's ragdoll data. Its effect shows only while the ped is ragdolled.

### Behavior

The bone is given as a bone tag, the same kind of value `GetPedBoneIndex` accepts. The game looks the tag up in the ped's skeleton; if the skeleton has no such bone, nothing is stored. Otherwise the vector is saved in a table kept for that ped, under that bone.

A call on the player with the bone tag 38142 and a scale of (1, 1, 1) ran without any error, and the tag resolved to a bone of the player's skeleton.

### Usage in the game scripts

One script calls it once while setting up a ped, together with `SetRagdollBlockingFlags` and several ped config flags, passing bone tag 38142 and a vector it keeps in a global variable.

### Notes

The visible effect on a ragdoll could not be observed from a script, and the meaning of each component of the vector (a scale per axis is assumed) is not confirmed.

## Parameters
* **ped**: The ped whose ragdoll data is changed.
* **boneTag**: Tag of the bone to scale, as accepted by GetPedBoneIndex (the game scripts pass 38142).
* **scale**: Scale vector stored for that bone.

## Research
```json
{
 "rva": "0x04BDA4E0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0
}
```
