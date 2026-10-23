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
local combined = LuaQ.from({
    { name = "Ada", role = "mage" },
    { name = "Bryn", role = "ranger" },
})
    :concat({
        { name = "Cato", role = "mage" },
    })
    :toTable()
-- The second party list follows the first
```

## See also

[[Union]] · [[Zip]] · [[Functions]]
