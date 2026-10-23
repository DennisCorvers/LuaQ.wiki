# Enumerable:pairs

Returns an iterator tuple for traversing an `Enumerable` in a generic-for loop.

## Syntax

```lua
iterator, state, initialIndex = values:pairs()
```

## Parameters

This method has no parameters.

## Returns

The iterator function, its state, and its initial index.

## Remarks

Use the method form for portable iteration. Whether plain `pairs(values)`
honors `__pairs` depends on the Lua runtime.

## Example

```lua
local inventory = LuaQ.from({
    { slot = "weapon", item = "Noxious staff" },
    { slot = "armor", item = "Virtus robe" },
})

for index, entry in inventory:pairs() do
    print(index, entry.slot, entry.item)
end
```

## See also

[[Ipairs]] · [[Foreach]] · [[Functions]]
