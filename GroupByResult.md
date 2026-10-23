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
local totals = LuaQ.from({
    { role = "mage", score = 12 },
    { role = "mage", score = 15 },
    { role = "ranger", score = 8 },
})
    :groupByResult(
        function(player) return player.role end,
        function(player) return player.score end,
        function(role, scores)
            return { role = role, total = LuaQ.sum(scores) }
        end
    )
    :toTable()
```

## See also

[[GroupBy]] · [[Queries and Collections]] · [[Operators]]
