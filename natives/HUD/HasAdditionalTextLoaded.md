---
ns: HUD
confidence: verified-medium
---
## HAS_ADDITIONAL_TEXT_LOADED

```c
// 0x6B56EBD5447CE98C
int HAS_ADDITIONAL_TEXT_LOADED(int threadId);
```

Despite its name, this does not query text loading: it returns the tag scope that a script thread registered with _SETUP_SCRIPT_THREAD_TAG_SCOPE, or 0 when the thread has none or is not valid.

### What it reads
The handler resolves the script thread id (thread must exist, its state byte must not be 4, 5, 6 or 7, and a flag byte at +0x398 must be non-zero, otherwise the id becomes 0) and returns the 32-bit value stored at offset 0x424 of that thread. That is exactly the field written by _SETUP_SCRIPT_THREAD_TAG_SCOPE(threadId, scope). It is the getter of that setter.

### Usage in scripts
Nearly every game script calls it as `HasAdditionalTextLoaded(GetIdOfThisThread())` and passes the result as the second argument of _TAG_GET_TRANSFORM, i.e. the scope in which a tag is looked up. The value is a 32-bit hash-like scope id (it comes back as a signed int in Lua; mask with 0xFFFFFFFF to see the unsigned value).

### Observed behaviour
- Thread id 0, unknown thread ids, and threads that never registered a scope return 0. Called from a console/test script, GetIdOfThisThread() is 0, so the call returns 0 there.
- Enumerating all threads with ScriptThreadIteratorReset / ScriptThreadIteratorGetNextThreadId, only 2 of 5 threads returned a non-zero scope in the run.
- It only reads memory, so it is safe to call, unlike the _TAG_* natives.

### Uncertain
The meaning of the scope value (which tag set it designates) was not decoded, and the setter was not called from Lua, so a set-then-get round trip was not exercised.

## Parameters
* **threadId**: Script thread id, as returned by GetIdOfThisThread or ScriptThreadIteratorGetNextThreadId. Ids of threads that do not exist (including 0) give 0.

## Return value
The tag scope id registered for that script thread (signed 32-bit), or 0 if there is none or the thread is not valid.

## Examples
List the script threads that registered a tag scope

```lua
local scopes = {}
ScriptThreadIteratorReset()
local threadId = ScriptThreadIteratorGetNextThreadId()
while threadId ~= 0 do
    local scope = HasAdditionalTextLoaded(threadId)
    if scope ~= 0 then
        scopes[#scopes + 1] = {threadId = threadId, scope = scope}
    end
    threadId = ScriptThreadIteratorGetNextThreadId()
end
for _, entry in ipairs(scopes) do
    print(('Thread %d has tag scope 0x%08X'):format(entry.threadId, entry.scope & 0xFFFFFFFF))
end
```

## Research
```json
{
 "rva": "0x03E88C40",
 "calls": 7112,
 "arg_cells": 1,
 "return_cells": 1
}
```
