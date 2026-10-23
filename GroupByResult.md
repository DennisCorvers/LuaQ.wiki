# Enumerable:groupByResult

Groups values by key and transforms each complete group into a result.

## Syntax

```lua
results = source:groupByResult(keySelector, elementSelector, resultSelector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `keySelector` | `function(value)` | Returns the key for the group. |
| `elementSelector` | `function(value)` (optional) | Projects values stored in each group. Pass `nil` if omitted. |
| `resultSelector` | `function(key, elements)` | Produces the result for one group. Required. |

## Returns

A deferred `Enumerable` of group results. Group enumeration order is
unspecified.

## Remarks

Because Lua arguments are positional, pass `nil` as the second argument to
provide a result selector without an element selector.

## Example

```lua
local summaries = LuaQ.from({
    { role = "mage", name = "Ada", damage = 1200 },
    { role = "mage", name = "Cato", damage = 950 },
    { role = "ranger", name = "Bryn", damage = 870 },
})
    :groupByResult(
        function(player) return player.role end,
        function(player) return player.damage end,
        function(role, damageValues)
            return { role = role, totalDamage = LuaQ.sum(damageValues) }
        end
    )
    :toTable()
-- One summary per combat role
```

## See also

[[GroupBy]] · [[ToLookup]] · [[Functions]]
