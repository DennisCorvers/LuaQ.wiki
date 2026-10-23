# Enumerable:intersect

Returns unique values from the source whose selected keys are also found in a
second iterable.

## Syntax

```lua
common = source:intersect(second, keySelector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `second` | iterable | Values to compare against. |
| `keySelector` | `function(value, sourceKey)` (optional) | Selects comparison keys for both inputs. |

## Returns

A deferred `Enumerable` containing matching source values, at most once per
key, in source iteration order.

## Remarks

Without a selector, values themselves are used as keys. With a selector, the
same selector is applied to both inputs. Selected keys must not be `nil`.

## Example

```lua
local common = LuaQ.from({ 1, 2, 2, 3 })
    :intersect({ 2, 3 })
    :toTable()
-- { 2, 3 }
```

## See also

[[Unique]] · [[Difference]] · [[Union]] · [[Operators]]
