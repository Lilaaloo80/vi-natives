---
ns: TXD
aliases: ["_DOES_TYPED_ASSET_EXIST"]
confidence: rage.tools iter2-medium
---
## _DOES_TEXTURE_DICT_EXIST

```c
// 0xD1ACB47F05307118
BOOL _DOES_TEXTURE_DICT_EXIST(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044BDCA0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "64-bit key binary-searched in the asset key tables _REQUEST_TEXTURE_DICTS_ASYNC uses; scripts keep only the TxdHashString values for which it is true, then pass that TxdHashString[] to _REQUEST_TEXTURE_DICTS_ASYNC. Sorts DOES_TEXT_LABEL_EXIST < x < ENABLE.."
}
```
