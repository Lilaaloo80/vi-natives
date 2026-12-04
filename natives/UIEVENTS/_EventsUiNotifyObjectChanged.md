---
ns: UIEVENTS
confidence: rage.tools exe-behaviour-medium
---
## _EVENTS_UI_NOTIFY_OBJECT_CHANGED

```c
// 0x507C851CDE6B95C6
void _EVENTS_UI_NOTIFY_OBJECT_CHANGED(Any object);
```

Tells the UI event system that several fields of a script-owned UI object changed at once, so the whole object is re-read instead of notifying field by field.

### Behaviour (from the handler)

The handler takes the native lock and passes the object address to an internal routine, which does nothing unless the UI manager's enabled flag (byte at +0x82B10 of the manager) is 1.

The routine builds a notice of change type 2 with the default source key 0x3E97B7D7. It first looks the address up in an internal handle table of the current thread (the lookup is requested with its insert flag set), and the notice stores the resulting handle. The notice is then appended to the manager's pending-event queue (+0x1A48). Unlike the field variants there is no check that the address lies in the script heap before this lookup, and one outcome of the lookup (the returned index equals a stored sentinel value) leads to an INT3 breakpoint trap in the code.

### Usage pattern

Only 12 call sites, all in `gamemodes.cs`. Scripts write several fields of the same object (text, flags, a 64-bit handle) and then notify the object once, e.g. `p1.f_70 = flag; p1.f_80 =...; p1.f_78 =...; EventsUiNotifyObjectChanged(p1)`. The argument is the object itself (a script pointer, a list item or `this.f_1B8`), not the address of one field.

Sibling natives: `_EVENTS_UI_NOTIFY_FIELD_CHANGED` and `_EVENTS_UI_NOTIFY_FIELD_CHANGED_BY_HASH` for single fields.

### Not tested

Not run: it only has an effect for a live script-owned UI object, which a vi-scripting script cannot build, and passing an address that is not a script object goes through the handle lookup described above without a guard, which could trap and freeze the shared game. Its UI-side effect was not observed; the description comes from the disassembly and the decompiled scripts. The Lua example is a transcription of the script pattern, not a run.

## Parameters
* **object**: Address of the script-owned UI object whose fields were modified.

## Examples
Notify once after updating several fields of an item

```lua
local function updateItem(item, enabled, label)
    item.enabled = enabled
    item.label = label
    EventsUiNotifyObjectChanged(item)
end
```

## Research
```json
{
 "rva": "0x044CCAB0",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(object*): FUN_1444d1190 -> FUN_14230c740(UI manager FUN_140787a40, object, default key): marks the script object dirty and queues a whole-object notice (type 2) on manager +0x1a48; call sites follow writes to several fields of one object; sorts after _EVENTS_UI_NOTIFY_FIELD_CHANGED and before PEEK_MESSAGE"
}
```
