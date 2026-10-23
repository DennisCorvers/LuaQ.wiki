# Enumerable.new

Constructs an `Enumerable` from a Lua iterator function and a context factory.

## Syntax

```lua
values = LuaQ.new(nextFunc, initialIndex, contextFactory)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `nextFunc` | `function(context, index)` | Returns the next control key and value; return a nil control key at the end. |
| `initialIndex` | any | Initial control value passed to `nextFunc`. |
| `contextFactory` | `function()` | Returns a fresh iterator context for each enumeration. |

## Returns

A new `Enumerable`.

## Remarks

Prefer `from`/`create` for ordinary supported iterables, and `createFrom` for
wrapping an existing iterator factory. Use `new` when directly implementing
the generic-for iterator protocol.

## Example

```lua
local players = {
    { name = "Ada", role = "mage" },
    { name = "Bryn", role = "ranger" },
}

local values = LuaQ.new(function(source, index)
    local nextIndex = index + 1
    if source[nextIndex] ~= nil then
        return nextIndex, source[nextIndex]
    end
end, 0, function()
    return players
end)
```

## See also

[[Create]] · [[CreateFrom]] · [[Functions]]
