# Enumerable:toLookup

Groups values from an iterable into arrays stored under selected keys.

## Syntax

```lua
lookup = values:toLookup(keySelector, elementSelector)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `keySelector` | `function(value, sourceKey)` | Returns the group key. |
| `elementSelector` | `function(value, sourceKey)` (optional) | Projects the value stored in the group. |

## Returns

A Lua table mapping each selected key to an array of matching values or
selected elements.

## Remarks

The key selector is required and must not return `nil`. The element selector
defaults to the original value. `toMultimap` is an alias.

## Example

```lua
local namesByRole = LuaQ.from({
    { name = "Ada", role = "mage" },
    { name = "Bryn", role = "ranger" },
    { name = "Cato", role = "mage" },
})
    :toLookup(
        function(player) return player.role end,
        function(player) return player.name end
    )
-- namesByRole.mage is { "Ada", "Cato" }
```

## See also

[[GroupBy]] · [[ToMap]] · [[Functions]]
