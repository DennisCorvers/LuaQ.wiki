# Enumerable:sequenceEquals

Determines whether two iterables contain equal values in the same order.

## Syntax

```lua
equal = values:sequenceEquals(other, comparer)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | iterable | Values to compare against. |
| `comparer` | `function(valueA, valueB)` (optional) | Must return `true` for a pair to compare equal. |

## Returns

`true` only when the iterables have the same length and every corresponding
pair compares equal.

## Remarks

Without a comparer, table values are compared recursively as sequences. A
custom comparer must return exactly `true`; `false` or `nil` means unequal.

## Example

```lua
local sameLoadout = LuaQ.from({
    { slot = "weapon", item = "Noxious staff" },
    { slot = "shield", item = "Spirit shield" },
})
    :sequenceEquals({
        { slot = "weapon", item = "Noxious staff" },
        { slot = "shield", item = "Spirit shield" },
    }, function(left, right)
        return left.slot == right.slot and left.item == right.item
    end)
-- true
```

## See also

[[Contains]] · [[IndexOf]] · [[Functions]]
