# Enumerable:map

Projects each value of an `Enumerable` into a new value. `map` is deferred: the
selector runs as the returned `Enumerable` is iterated.

## Syntax

```lua
projected = source:map(selector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `function(value, position)` | Produces the value to yield. Position is 1-based. |

## Returns

A new `Enumerable` containing the selector results. Selector results may be
`false`, but must not be `nil`.

## Remarks

`select` is an alias of `map`. The selector receives each source value and its
1-based position.

## Example

```lua
local squares = LuaQ.from({ 2, 3, 4 })
    :map(function(value) return value * value end)
    :toTable()
-- { 4, 9, 16 }
```

## See also

[[Where]] · [[FlatMap]] · [[Operators]]
