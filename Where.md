# Enumerable:where

Filters an `Enumerable` to include only values accepted by a predicate. `where`
is deferred: the predicate runs when the returned `Enumerable` is iterated.

## Syntax

```lua
filtered = source:where(predicate)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `function(value, position)` | Returns `true` to keep the value. Position is 1-based. |

## Returns

A new `Enumerable` containing values for which the predicate returns `true`.

## Remarks

The predicate must return the boolean `true` to retain a value. It receives the
value and its 1-based position in the source sequence.

## Example

```lua
local even = LuaQ.from({ 1, 2, 3, 4 })
    :where(function(value) return value % 2 == 0 end)
    :toTable()
-- { 2, 4 }
```

## See also

[[Map]] · [[Take]] · [[TakeWhile]] · [[Operators]]
