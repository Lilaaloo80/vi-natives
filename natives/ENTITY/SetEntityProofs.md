---
ns: ENTITY
confidence: verified-medium
---
## SET_ENTITY_PROOFS

```c
// 0x9076F4470511F663
void SET_ENTITY_PROOFS(Entity entity, int proofs, BOOL p2);
```

Makes an entity immune to kinds of damage. `proofs` is a bit mask, one bit per kind. 0 removes all proofs.

| Bit | Damage |
|---|---|
| 0x01 | bullets |
| 0x02 | fire |
| 0x04 | explosions |
| 0x08 | collisions and falls |
| 0x10 | melee |

The worker at 0x145BF2BC0 splits the mask into 8 flags and sets each in the entity's damage-proof component. The three high bits (0x20, 0x40, 0x80) also map to flags. Their meaning is not known.

Tested in the game on the player ped: each of the five bits alone blocked its damage kind. 0xFF blocked all of them.

Shipped scripts pass 2, 8, 55 (0x37) and 98 (0x62), mostly with `p2` false.

## Parameters
* **entity**: The entity.
* **proofs**: The bit mask above.
* **p2**: Unknown. Scripts pass false; one passes true with 98.

## Research
```json
{
 "rva": "0x03C14AC0",
 "calls": 607,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xFAEE099C6F890BB8 (SET_ENTITY_PROOFS)"
}
```
