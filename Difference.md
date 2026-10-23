# Enumerable:difference

Returns unique values from the source whose selected keys are not present in a
second iterable.

## Syntax

```lua
result = source:difference(second, keySelector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `second` | iterable | Values whose keys should be excluded. |
| `keySelector` | `function(value, sourceKey)` (optional) | Selects comparison keys for both inputs. |

## Returns

A deferred `Enumerable` containing values from the source that are absent from
`second`, with duplicates removed.

## Remarks

Without a selector, values themselves are compared as Lua table keys. With a
selector, the same selector is applied to both inputs. `except` is an alias.
Selected keys must not be `nil`.

## Example

```lua
local remaining = LuaQ.from({ 1, 2, 2, 3 })
    :difference({ 2 })
    :toTable()
-- { 1, 3 }
```

## See also

[[Unique]] · [[Union]] · [[Intersect]] · [[Operators]]
