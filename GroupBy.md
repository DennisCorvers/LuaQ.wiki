# Enumerable:groupBy

Groups source values by a key selected for each value.

## Syntax

```lua
groups = source:groupBy(keySelector, elementSelector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `keySelector` | `function(value)` | Returns the key for the group. |
| `elementSelector` | `function(value)` (optional) | Projects a value before it is added to its group. |

## Returns

A deferred `Enumerable` of key/group pairs. Each group is an array of values or
selected elements.

## Remarks

Groups are represented as a lookup table; iteration order between groups is
unspecified. Group keys must be valid Lua table keys and cannot be `nil`.

## Example

```lua
local grouped = LuaQ.from({
    { name = "Ada", role = "mage" },
    { name = "Bryn", role = "ranger" },
    { name = "Cato", role = "mage" },
})
    :groupBy(function(player) return player.role end)
    :toMap()
-- grouped.mage contains Ada and Cato
```

## See also

[[GroupByResult]] · [[Queries and Collections]] · [[Operators]]
