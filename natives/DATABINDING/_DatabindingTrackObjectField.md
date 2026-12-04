---
ns: DATABINDING
aliases: ["DATABINDING_WRITE_INT"]
confidence: rage.tools estimate low
---
## _DATABINDING_TRACK_OBJECT_FIELD

```c
// 0x471E04DBEAF88D46
void _DATABINDING_TRACK_OBJECT_FIELD(int key, Any* valueOrType, Any field);
```

Binds a field of the script object being visited to a data-binding key, passing the field's current value (or its type when it is still empty).

### How scripts use it

It is only called from the visitor-style virtual methods (`Method_5`) of script object types, always in the same pattern: `if (*field == 0) { _DATABINDING_TRACK_OBJECT_FIELD(key, typeof(T), field); } else { _DATABINDING_TRACK_OBJECT_FIELD(key, *field, field); }`, where `field` is `&this.f_XX` and `key` is a hash (`0x15E46DAB`, `0x0DAD1543`,...). The second argument is therefore the field's value, or a `typeof(...)` type token when the field is still zero; the third is the address of the field in the object.

### What the handler does (Ghidra, `0x1444CD080`)

It takes the native lock and forwards the key (32-bit), the address of the second argument cell and the third argument to `0x14133BC10`. That function fetches a global binding context (`0x14133BD60` returns a global pointer), returns without effect if the context, the field pointer or the second argument is null, checks that the field address lies inside the object registered by the context (offset below the object's size at `+0x70`), then calls two virtual methods of the context to register the field at that offset under the key. It has no return value.

### Why it was not run

It depends on a binding context and a registered script object, and its third argument is a raw pointer into script memory. Without a script object the call would be a no-op at best and could write through a bad pointer at worst, so it was documented from code only. The wording "write" in the name is misleading: the call registers a field binding rather than storing a value into an entry.

### Uncertain

The exact meaning of the key, the role of the two virtual calls and whether the field is read or written later by the binding system were not traced.

## Parameters
* **key**: Hash identifying the data-binding property the field is bound to.
* **valueOrType**: Current value of the field, or a type token when the field is still zero.
* **field**: Address of the field inside the script object being visited.

## Research
```json
{
 "rva": "0x044CD080",
 "calls": 3918,
 "arg_cells": 3,
 "return_cells": 0,
 "estimate": "DATABINDING::_DATABINDING_TRACK_OBJECT_FIELD",
 "estimate_confidence": "low",
 "estimate_evidence": "(hash, object-or-type, &field) -> 14133bc10 on databinding manager 149e24db0 (shared with _DATABINDING_IS_SOURCE_REGISTERED): finds the owning object of the field and calls vtable +8 then +0x10(hash, value type, offset); 3918 sites in generated Method_5 field visitors."
}
```
