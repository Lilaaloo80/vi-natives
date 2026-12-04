---
ns: UIEVENTS
confidence: rage.tools exe-behaviour-medium
---
## _EVENTS_UI_NOTIFY_FIELD_CHANGED

```c
// 0x635B9DBEC306DF1D
void _EVENTS_UI_NOTIFY_FIELD_CHANGED(Any field);
```

Tells the UI event system that a script-owned field was just written, so the UI data model re-reads it. Scripts call it right after storing a new value into a field of a UI view-model object.

### Behaviour (from the handler)

The handler takes the native lock, passes the field address to an internal routine and releases the lock. That routine does nothing at all unless the UI manager's enabled flag (byte at +0x82B10 of the manager) is 1.

The notice is queued with change type 2 and the default source key 0x3E97B7D7. When the call runs on the UI manager's own thread the notice is processed immediately; otherwise it is appended to the manager's pending-event queue (+0x1A48). The field address is converted into a handle of the script object that owns it by looking it up in the script heap; if the address does not belong to script memory the lookup yields 0 and no notice is queued.

### Usage pattern

Scripts always write the field first and notify second, often guarded by a comparison so that nothing is sent when the value did not change. The argument is the address of the field itself (not its value), typically a field of a UI model object, a field of a pointer parameter, or a local pointer to a field. Roughly 5,500 call sites in 70 scripts use it, including text fields assigned a created localized text.

Sibling natives: `_EVENTS_UI_NOTIFY_FIELD_CHANGED_BY_HASH` (same, with an explicit source key) and `_EVENTS_UI_NOTIFY_OBJECT_CHANGED` (whole object).

### Not tested

The native was not run: it only does something for a field inside a live script-owned UI model, which a vi-scripting script cannot build, and a buffer pointer outside the script heap may be queued unresolved and read later by the UI thread. Its UI-side effect is therefore not observed; everything above comes from the disassembly and the decompiled scripts. The Lua example below is a transcription of the script pattern, not a run.

## Parameters
* **field**: Address of the script field that was just modified. It must lie inside a script-owned UI object for the notice to be queued.

## Examples
Notify the UI after changing a field of a view-model object

```lua
local function setFieldAndNotify(field, newValue)
    if (field.value ~= newValue) then
        field.value = newValue
        EventsUiNotifyFieldChanged(field)
    end
end
```

## Research
```json
{
 "rva": "0x044CC9A0",
 "calls": 5519,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(field*) -> FUN_141517f60(UI manager, field, default key, 2) resolves the owning script object and queues a change notice; 5519 calls, each right after a store to the same field (f_8=0; notify; f_8=1; notify)"
}
```
