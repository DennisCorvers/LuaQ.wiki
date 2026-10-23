# Enumerable:sortDescending

Sorts values in descending order using Lua's `>` comparison.

## Syntax

```lua
ordered = source:sortDescending()
```

## Parameters

This method has no parameters.

## Returns

A deferred `Enumerable` that buffers and sorts the source values when
enumerated.

## Remarks

Values must be comparable with Lua's `>` operator. `orderDecending` (with this
spelling) is an alias.

## Example

```lua
local orderedDrops = LuaQ.from({ "Coins", "Abyssal whip", "Rune platebody" })
    :sortDescending()
    :toTable()
-- Sorts item names in descending lexicographic order
```

## See also

[[Sort]] · [[SortByDescending]] · [[ThenByDecending]] · [[Functions]]
