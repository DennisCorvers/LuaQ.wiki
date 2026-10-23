# Enumerable:sort

Sorts values in ascending order using Lua's `<` comparison.

## Syntax

```lua
ordered = source:sort()
```

## Parameters

This method has no parameters.

## Returns

A deferred `Enumerable` that buffers and sorts the source values when
enumerated.

## Remarks

Values must be comparable with Lua's `<` operator. Sorting is performed when
the result is enumerated, not when `sort` is called. `order` is an alias.

## Example

```lua
local ordered = LuaQ.from({ 3, 1, 2 }):sort():toTable()
-- { 1, 2, 3 }
```

## See also

[[SortDescending]] · [[SortBy]] · [[ThenBy]] · [[Operators]]
