---
ns: UILOG
confidence: verified-medium
---
## UILOG_SET_CACHED_OBJECTIVE

```c
// 0xBB8C275AF34A2E1E
void UILOG_SET_CACHED_OBJECTIVE(Any text);
```

Copies a localized text object into the cached objective slot, without displaying it. A later _UILOG_PRINT_CACHED_OBJECTIVE call shows the text on the HUD.

### Behaviour
- The argument is the text object returned by `_CREATE_LOCALIZED_TEXT(0, labelHash, nil)`. Scripts pass it straight from that call (797 call sites).
- Setting alone shows nothing: `UILOG_HAS_DISPLAYED_CACHED_OBJECTIVE` stayed false after the set and became true only after `_UILOG_PRINT_CACHED_OBJECTIVE`.
- The displayed text appeared as a white line near the bottom centre of the screen (label 0xAD12E456 resolved to "Interphone").
- If the objective is already being displayed, calling this native again refreshes the display: with a first print of 1500 ms, a second set 0.5 s later was still displayed 3 s after the print, and gone about 9 s after the set. This matches the static reading (the handler re-runs the print routine with 7500 ms when the displayed flag is set).
- Setting while nothing is displayed does not display anything.

### Empty texts
If the label does not resolve in the current context the text object is empty (`_IS_LOCALIZED_TEXT_EMPTY` returns true). The set is then accepted but a following print does nothing and `UILOG_HAS_DISPLAYED_CACHED_OBJECTIVE` stays false. In the test session the labels 0x32ECE0B8, 0xB90B4805, 0x06256278 and 0x181F2823 resolved to empty text, while 0xAD12E456 resolved to a real text.

### Static notes
The handler takes the native lock, resolves the text to its string and copies at most 512 bytes into the cached objective object (text at +0x130). It does not use a game script thread.

### Uncertain
Why some labels resolve to empty text (string table or script context not loaded) was not determined.

## Parameters
* **text**: The localized text object returned by _CREATE_LOCALIZED_TEXT (table 0, label hash). Its string is copied into the cached objective.

## Examples
Show an objective text for five seconds

```lua
UilogSetCachedObjective(CreateLocalizedText(0, 0xAD12E456, nil))
UilogPrintCachedObjective(5000)
```

## Research
```json
{
 "rva": "0x044CD4F0",
 "calls": 797,
 "arg_cells": 1,
 "return_cells": 0
}
```
