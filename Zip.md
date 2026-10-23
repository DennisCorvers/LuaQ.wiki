# Enumerable:zip

Combines corresponding values from two iterables using an optional result
selector.

## Syntax

```lua
zipped = source:zip(second, resultSelector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `second` | iterable | The iterable paired with the source. |
| `resultSelector` | `function(valueA, valueB)` (optional) | Produces one output value from each pair. |

## Returns

A deferred `Enumerable` that ends as soon as either input is exhausted.
Without a result selector, each output is a two-element table `{ valueA,
valueB }`.

## Remarks

The result selector receives values from the two inputs, not their source keys.

## Example

```lua
local sums = LuaQ.from({ 1, 2, 3 })
    :zip({ 10, 20 }, function(a, b) return a + b end)
    :toTable()
-- { 11, 22 }
```

## See also

[[Concat]] · [[Map]] · [[Operators]]
