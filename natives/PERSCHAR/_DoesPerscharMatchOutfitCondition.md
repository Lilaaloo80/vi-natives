---
ns: PERSCHAR
confidence: verified-descriptive
---
## _DOES_PERSCHAR_MATCH_OUTFIT_CONDITION

```c
// 0x99AD1AF85893C271
BOOL _DOES_PERSCHAR_MATCH_OUTFIT_CONDITION(int perscharHash, int conditionHash);
```

Tells whether a persistent character's current outfit satisfies a named outfit condition, such as the ones scripts use to react to what Lucia or Jason is wearing.

### How the answer is computed

The condition is a hash that selects an entry of a table in the game's data. The entry lists items with a score; the native adds the scores of the items the character's ped wears right now (plus a bonus when the character's record carries the matching flag) and returns true when the total reaches the entry's threshold. The names behind the hashes are not known; scripts pass fixed values such as `0x06B3174C`, `0xF263EEE5`, `0x434FA23F`, `0x9D84E0AF`, `0x57CFC611` and `0x142A9FB5`, and test several in a row (`a || b || c`) to ask whether the character is in any of a group of outfits before triggering a line of dialogue or a reaction.

### Results

- Lucia and Jason in their default outfit match none of `0x06B3174C`, `0xF263EEE5` and `0x434FA23F`.
- A condition hash that is not in the table, a condition of 0 and an unknown character all return false.
- The check works on the character's ped, so it is false for a character that has no ped in the world.

The native only reads: it changes nothing about the character. The true case was not reached in the game, because that needs the character to wear one of the matching items, which cannot be put on from a script yet.

## Parameters
* **perscharHash**: Hash of the persistent character, for example joaat('player_jason'), or the value of GetPlayerCharacterHash or GetPartnerPlayerCharacterHash.
* **conditionHash**: Hash of an outfit condition from the game's data. Scripts pass fixed values; their names are not known.

## Return value
true when the character's current outfit satisfies the condition, false otherwise, including for an unknown character or condition.

## Examples
Check whether Jason wears anything matching three outfit conditions

```lua
local conditions = {0x06B3174C, 0xF263EEE5, 0x434FA23F}
local results = {}
for _, condition in ipairs(conditions) do
    local matches = DoesPerscharMatchOutfitCondition('player_jason', condition)
    print(('player_jason, condition 0x%08X: %s'):format(condition, tostring(matches)))
    results[#results + 1] = matches
end
```

## Research
```json
{
 "rva": "0x03E83E10",
 "calls": 58,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "PERSCHAR::_DOES_PERSCHAR_MATCH_OUTFIT_CONDITION",
 "estimate_confidence": "low",
 "estimate_evidence": "perschar hash -> its ped, then the same outfit condition table 0x14ab569e0 check (0x1427a3dc0); scripts pass _GET_PLAYER_CHARACTER_HASH / _GET_PARTNER_PLAYER_CHARACTER_HASH with 0x434FA23F, 0x9D84E0AF, 0x57CFC611"
}
```
