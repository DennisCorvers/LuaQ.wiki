# Enumerable.deepCopy

Recursively copies a value and any tables nested inside it.

## Syntax

```lua
copy = LuaQ.deepCopy(value)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | any | Value to copy. |

## Returns

A recursive copy for tables. Non-table values are returned unchanged.

## Remarks

Nested table keys and values are copied recursively. This function does not
preserve metatables or handle cyclic references.

## Example

```lua
local loadout = {
    weapon = { name = "Noxious staff", perks = { "Aftershock", "Precise" } },
}

local editableLoadout = LuaQ.deepCopy(loadout)
editableLoadout.weapon.perks[1] = "Equilibrium"
-- loadout.weapon.perks[1] remains "Aftershock"
```

## See also

[[ToTable]] · [[Functions]]
