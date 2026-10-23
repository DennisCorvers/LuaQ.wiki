# Enumerable:flatMap

Projects each source value to an iterable and flattens the projected iterables
into one `Enumerable`. `flatMap` is deferred.

## Syntax

```lua
flattened = source:flatMap(selector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `function(value, position)` | Returns a table iterable for the source value. Position is 1-based. |

## Returns

A new `Enumerable` containing the values of each selected iterable in source
order.

## Remarks

`selectMany` is an alias of `flatMap`. Each selector result must be a table
supported by LuaQ's iterator setup.

## Example

```lua
local values = LuaQ.from({ 1, 2 })
    :flatMap(function(value) return { value, value * 10 } end)
    :toTable()
-- { 1, 10, 2, 20 }
```

## See also

[[Map]] · [[Concat]] · [[Operators]]
