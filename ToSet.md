# Enumerable:toSet

Converts an iterable into a Lua table used as a set.

## Syntax

```lua
set = values:toSet(keySelector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `keySelector` | `function(value, sourceKey)` (optional) | Selects the set key for each value. |

## Returns

A Lua table where each selected key maps to `true`.

## Remarks

Without a selector, each value is used as a key. Keys must be valid Lua table
keys; duplicates collapse into one entry.

## Example

```lua
local roles = LuaQ.from({
    { name = "Ada", role = "mage" },
    { name = "Bryn", role = "ranger" },
    { name = "Cato", role = "mage" },
})
    :toSet(function(player) return player.role end)
-- roles.mage and roles.ranger are true
```

## See also

[[Unique]] · [[ToMap]] · [[Functions]]
