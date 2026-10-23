# Enumerable:any

Determines whether an iterable contains any values, or any values that satisfy
a predicate.

## Syntax

```lua
exists = values:any(predicate)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `function(value, sourceKey)` (optional) | Returns `true` for a matching value. |

## Returns

`true` when the iterable is non-empty if no predicate is supplied, or when at
least one predicate call returns exactly `true`. Otherwise `false`.

## Remarks

The predicate receives the source iterator key. `any` stops once it finds a
match.

## Example

```lua
local hasLowSupplies = LuaQ.from({
    { name = "Ada", potions = 8 },
    { name = "Bryn", potions = 2 },
})
    :any(function(player) return player.potions < 3 end)
-- true
```

## See also

[[All]] · [[Count]] · [[Functions]]
