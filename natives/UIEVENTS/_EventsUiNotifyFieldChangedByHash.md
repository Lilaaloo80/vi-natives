---
ns: UIEVENTS
confidence: rage.tools exe-behaviour-medium
---
## _EVENTS_UI_NOTIFY_FIELD_CHANGED_BY_HASH

```c
// 0x329EE9EE5730DA8C
void _EVENTS_UI_NOTIFY_FIELD_CHANGED_BY_HASH(int sourceHash, Any field);
```

Same as _EVENTS_UI_NOTIFY_FIELD_CHANGED, but the change notice carries an explicit 32-bit source hash chosen by the script instead of the default key. Scripts call it right after writing a field of a UI model object.

### Behaviour (from the handler)

The handler takes the native lock and passes the hash and the field address to an internal routine, which does nothing unless the UI manager's enabled flag (byte at +0x82B10 of the manager) is 1.

The notice has change type 2 and carries the hash given by the script. When the call runs on the thread recorded by the UI manager the notice is handled immediately. Otherwise it is queued on the manager's pending-event queue (+0x1A48): if the field address lies in the script heap it is converted to a handle of the owning script object (nothing is queued when that lookup gives 0), and an address outside the script heap is queued as a raw pointer.

The first argument is a name hash that tags the notice; it is not interpreted by the native itself. How the UI consumer uses the hash was not traced.

### Usage pattern

About 1,170 call sites in 14 scripts. The field is written first (often only when its value changed), then the native is called with the field's address. The hash is mostly a compile-time constant (0xE121798B, 0xAAE9639C, 0x87BA8D29, 0x300E0D34 are the most common) or `Hash("shop_controller_menu")`, and in a few places a value read from an object field (`p0.f_8`).

### Not tested

Not run: it only has an effect for a field inside a live script-owned UI model, which a vi-scripting script cannot build, and a buffer pointer outside the script heap may be queued as a raw pointer and read later by the UI thread. The Lua example is a transcription of the script pattern, not a run.

## Parameters
* **sourceHash**: 32-bit hash attached to the change notice as its source key. Scripts pass a constant or a joaat hash of a name such as 'shop_controller_menu'.
* **field**: Address of the script field that was just modified. It should lie inside a script-owned UI object.

## Examples
Notify the UI of a changed field under a named source

```lua
local function setFieldAndNotify(field, newValue)
    field.value = newValue
    EventsUiNotifyFieldChangedByHash('shop_controller_menu', field)
end
```

## Research
```json
{
 "rva": "0x044CC950",
 "calls": 1175,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(hash, field*) -> FUN_1456b6b10(UI manager, &hash, field, 2) queues a change notice; every call stores the field after an Equals check, then passes one fixed source hash (0x87BA8D29 for f_28, f_29 and f_2C); sorts before 0x635B"
}
```
