# Enumerable:takeWhile

Returns values from the beginning of an `Enumerable` while a predicate accepts
each value. Enumeration stops at the first value the predicate rejects.

## Syntax

```lua
prefix = source:takeWhile(predicate)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `function(value, position)` | Returns `true` to keep the value and continue. Position is 1-based. |

## Returns

A deferred `Enumerable` containing the initial consecutive values accepted by
the predicate.

## Remarks

The predicate must return exactly `true` to continue. Values after the first
rejected value are not examined.

## Example

```lua
local prefix = LuaQ.from({ 2, 4, 6, 7, 8 })
    :takeWhile(function(value) return value % 2 == 0 end)
    :toTable()
-- { 2, 4, 6 }
```

## See also

[[Take]] · [[Where]] · [[Operators]]
