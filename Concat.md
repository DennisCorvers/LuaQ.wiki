# Enumerable:concat

Concatenates the current `Enumerable` with a second iterable.

## Syntax

```lua
combined = source:concat(second)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `second` | iterable | Values to enumerate after the source ends. |

## Returns

A deferred `Enumerable` that yields the source values followed by the values
from `second`.

## Remarks

The second argument may be a Lua table or another supported iterable. Source
ordering is preserved within each input.

## Example

```lua
local combined = LuaQ.from({ 1, 2 })
    :concat({ 3, 4 })
    :toTable()
-- { 1, 2, 3, 4 }
```

## See also

[[Union]] · [[Zip]] · [[Operators]]
