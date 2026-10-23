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
local ordered = LuaQ.from({
    { name = "Ada", level = 92 },
    { name = "Bryn", level = 78 },
    { name = "Cato", level = 99 },
})
    :sortByDescending(function(player) return player.level end)
    :map(function(player) return player.name end)
    :toTable()
-- { "Cato", "Ada", "Bryn" }
```

## See also

[[SortBy]] · [[SortDescending]] · [[ThenByDecending]] · [[Functions]]
