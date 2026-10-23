# Enumerable:sortByDescending

Sorts source values in descending order by a value returned from a selector.

## Syntax

```lua
ordered = source:sortByDescending(selector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `function(value)` | Returns the sort key for a value. |

## Returns

A deferred `Enumerable` containing the original values in descending key
order.

## Remarks

The selector is evaluated during sorting. Selected keys must be comparable
with Lua's `>` operator. `orderByDecending` (with this spelling) is an alias.

## Example

```lua
local ordered = LuaQ.from({ 2, 9, 4 })
    :sortByDescending(function(value) return value end)
    :toTable()
-- { 9, 4, 2 }
```

## See also

[[SortBy]] · [[SortDescending]] · [[ThenByDecending]] · [[Operators]]
