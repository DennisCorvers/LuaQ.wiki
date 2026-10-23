# Enumerable:sortBy

Sorts source values in ascending order by a value returned from a selector.

## Syntax

```lua
ordered = source:sortBy(selector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `function(value)` | Returns the sort key for a value. |

## Returns

A deferred `Enumerable` containing the original values in ascending key order.

## Remarks

The selector is evaluated during sorting. Selected keys must be comparable
with Lua's `<` operator. `orderBy` is an alias.

## Example

```lua
local players = {
    { name = "Bryn", combatLevel = 126 },
    { name = "Ada", combatLevel = 138 },
}

local ordered = LuaQ.from(players)
    :sortBy(function(player) return player.combatLevel end)
    :map(function(player) return player.name end)
    :toTable()
-- { "Bryn", "Ada" }
```

## See also

[[Sort]] · [[SortByDescending]] · [[ThenBy]] · [[Functions]]
