# Enumerable:take

Returns at most a specified number of values from the beginning of an
`Enumerable`.

## Syntax

```lua
prefix = source:take(count)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `count` | non-negative integer | Maximum number of values to return. |

## Returns

A deferred `Enumerable` containing no more than `count` values.

## Remarks

The count must be a non-negative integer. A count of zero produces an empty
sequence; a count larger than the source returns all available values.

## Example

```lua
local nearbyPlayers = LuaQ.from({
    { name = "Ada", distance = 2 },
    { name = "Bryn", distance = 4 },
    { name = "Cato", distance = 8 },
})
    :take(2)
    :toTable()
-- Only the first two nearby players
```

## See also

[[TakeWhile]] · [[Where]] · [[Functions]]
