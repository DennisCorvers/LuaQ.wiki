# Enumerable:thenByDecending

Adds a descending sort criterion after the criteria of a previous sort.

## Syntax

```lua
ordered = source:sortBy(primarySelector):thenByDecending(selector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `function(value)` | Returns the next descending sort key. |

## Returns

The sorted `Enumerable`, with the additional criterion appended.

## Remarks

The method is spelled `thenByDecending` in the current API. Call it on an
`Enumerable` returned by a sort method or another chained sort criterion.

## Example

```lua
local ordered = LuaQ.from(players)
    :sortBy(function(player) return player.role end)
    :thenByDecending(function(player) return player.score end)
```

## See also

[[SortBy]] · [[ThenBy]] · [[Operators]]
