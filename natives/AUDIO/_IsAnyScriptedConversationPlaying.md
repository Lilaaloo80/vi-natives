---
ns: AUDIO
confidence: verified-medium
---
## _IS_ANY_SCRIPTED_CONVERSATION_PLAYING

```c
// 0x6BB86CE0A5ECA795
BOOL _IS_ANY_SCRIPTED_CONVERSATION_PLAYING(BOOL onlyCurrentScript);
```

Returns true if any scripted conversation is currently playing; with the argument set, only conversations started by the calling script count.

### Argument
With `false` every conversation in the game's list counts. With `true` only conversations whose owner thread is the calling script thread count. The scripts always pass `true`. From a vi-scripting script the conversation was created by the same caller, so both values returned true while it played.

### What counts as playing
A conversation counts when its internal state is 5 or higher (the state reported by `GetScriptedConversationState` while it is loaded and being played, then playing), so a conversation that is only created or still loading does not count. `IsAnyScriptedConversationOngoing` is the same loop without the state test. Once the conversation ended or was stopped the native returns false again.

### Caveats
The positive case was observed in one run only. In later runs the same conversation was destroyed by the game while loading (state 2 then 0) and never reached playing, for a reason that was not identified. The owner-thread filter was decoded from the executable but only tested with the creating caller, not with a conversation owned by another script.

## Parameters
* **onlyCurrentScript**: If true, only conversations started by the calling script thread count; if false, any conversation counts.

## Return value
True if a counted conversation is in the playing state, false otherwise.

## Examples
Check whether any conversation is playing

```lua
local anyPlaying = IsAnyScriptedConversationPlaying(false)
local ownScriptPlaying = IsAnyScriptedConversationPlaying(true)
print(('any: %s, started by this script: %s'):format(tostring(anyPlaying), tostring(ownScriptPlaying)))
```

## Research
```json
{
 "rva": "0x04BF5460",
 "calls": 25,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "144c078e0 -> 142aa6d00: any conversation in the DAT_14ab739c0 list (+0xa58, count +0xb78) with state +0x19c >= 5; arg true limits it to the current thread (+0x1c4 == FUN_144f61e80); _IS_ANY_SCRIPTED_CONVERSATION_ONGOING (142aa6c70) is the same loop without the state test"
}
```
