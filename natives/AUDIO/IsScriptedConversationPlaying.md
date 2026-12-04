---
ns: AUDIO
confidence: verified-medium
---
## IS_SCRIPTED_CONVERSATION_PLAYING

```c
// 0xD099E30AE1338986
BOOL IS_SCRIPTED_CONVERSATION_PLAYING(int conversationId);
```

Returns true while the scripted conversation with the given id is playing, false otherwise.

### Id
The id is the conversation root hash passed to `CreateNewScriptedConversation`. Id 0 and ids that were never created return false.

### Observed states
With `GetScriptedConversationState` (a related native): after `PlayScriptedConversation` the conversation reported true already at state 5 (loaded, play requested) and stayed true at state 6 (playing); once it ended on its own (about 1.4 s for the tested root) the state fell back to 0 and the native returned false. `StopScriptedConversation` makes it return false immediately.

### Decoded from the executable
The game looks the id up in its list of conversations (ids 0 and conversations in the finished state 8 are skipped), then returns true for state 6, for state 7 when flag 0x8 is set, and for states below 6 when `(flags & 0x18) == 8`; false for state 7 with flag 0x10.

### Caveats
With the tested root (0x1F8C4936), in several tests the conversation was destroyed right after creation (state 1, 2, then 0) and never played, so a negative reading right after `PlayScriptedConversation` is not conclusive on its own. The numeric meaning of the states is inferred from these observations, not proven. The positive case was observed in one run only.

## Parameters
* **conversationId**: Conversation root hash, the same value passed to CreateNewScriptedConversation.

## Return value
True while the conversation is playing, false if it is unknown, not started or finished.

## Examples
Play a conversation and wait until it is over

```lua
local conversation = 0x1F8C4936
local sawPlaying = false
if CreateNewScriptedConversation(conversation) then
    AddPedToConversation(conversation, PlayerPedId(), joaat('lucia'))
    PreloadScriptedConversation(conversation)
    local deadline = GetGameTimer() + 3000
    while GetScriptedConversationState(conversation) ~= 5 and GetGameTimer() < deadline do
        Wait(50)
    end
    PlayScriptedConversation(conversation)
    deadline = GetGameTimer() + 8000
    while IsScriptedConversationPlaying(conversation) and GetGameTimer() < deadline do
        sawPlaying = true
        Wait(100)
    end
    print(('conversation playing: %s'):format(tostring(IsScriptedConversationPlaying(conversation))))
end
```

## Research
```json
{
 "rva": "0x04BF69D0",
 "calls": 6874,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x1ECC76792F661CF5 (IS_SCRIPTED_CONVERSATION_PLAYING)"
}
```
