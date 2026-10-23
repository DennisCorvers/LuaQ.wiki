# Enumerable:thenBy

Adds an ascending sort criterion after the criteria of a previous sort.

## Syntax

```lua
ordered = source:sortBy(primarySelector):thenBy(selector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `function(value)` | Returns the next ascending sort key. |

## Returns

The sorted `Enumerable`, with the additional criterion appended.

## Remarks

Call `thenBy` on an `Enumerable` returned by `sort`, `sortDescending`,
`sortBy`, `sortByDescending`, or another `thenBy` method. Criteria are
evaluated in the order added.

## Example

```lua
local ordered = LuaQ.from(players)
    :sortBy(function(player) return player.role end)
    :thenBy(function(player) return player.name end)
```

## See also

[[SortBy]] · [[ThenByDecending]] · [[Operators]]
