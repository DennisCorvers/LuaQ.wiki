# Operators

The operators on this page are chainable and return an `Enumerable`. Callback
indexes are 1-based positions unless noted otherwise.

## Filter and project

- `where(predicate)` keeps values for which `predicate(value, position)` returns
  `true`.
- `map(selector)` transforms each value with `selector(value, position)`.
  `select` is an alias.
- `flatMap(selector)` transforms each value into an iterable and flattens the
  resulting iterables. `selectMany` is an alias.
- `take(count)` returns at most `count` values from the beginning. The count
  must be a non-negative integer.
- `takeWhile(predicate)` returns values from the beginning until the predicate
  first returns something other than `true`.

```lua
local names = LuaQ.from(players)
    :where(function(player) return player.level >= 50 end)
    :map(function(player) return player.name end)
    :take(10)
    :toTable()
```

## Combine

- `concat(second)` appends the values from a second iterable.
- `unique(keySelector?)` returns the first value for each unique key.
  Without a selector, each value itself is used as the key. `distinct` is an
  alias.
- `difference(second, keySelector?)` returns values from the first input that
  are not present in the second, comparing selected keys when provided.
  `except` is an alias.
- `union(second, keySelector?)` returns unique values from both inputs.
- `intersect(second, keySelector?)` returns unique values from the first input
  that also occur in the second.
- `zip(second, resultSelector?)` combines corresponding values and stops when
  either input ends. The selector receives `(valueFromFirst, valueFromSecond)`;
  without one, each result is a two-element table.

Set-operation selectors receive `(value, sourceKey)`. Selected keys are used as
Lua table keys, so they must not be `nil`.

## Group

- `groupBy(keySelector, elementSelector?)` returns groups keyed by the selected
  key. The optional element selector projects values within each group.
- `groupByResult(keySelector, elementSelector, resultSelector)` transforms each
  group into a result. Pass `nil` for `elementSelector` when it is omitted.
  The result selector receives `(groupKey, elements)`.

```lua
local namesByRole = LuaQ.from(players)
    :groupBy(
        function(player) return player.role end,
        function(player) return player.name end
    )
    :toMap()
```

## Sort

- `sort()` / `sortDescending()` sort values directly.
- `sortBy(selector)` / `sortByDescending(selector)` sort by a selected key.
- `thenBy(selector)` adds an ascending criterion to an existing sort.
- `thenByDecending(selector)` adds a descending criterion to an existing sort.
- `order`, `orderDecending`, `orderBy`, and `orderByDecending` are aliases for
  `sort`, `sortDescending`, `sortBy`, and `sortByDescending`, respectively.

Sort selectors receive the value. Chained criteria are evaluated in the order
they are added. The descending method is spelled `thenByDecending` in the
current API.

```lua
local ordered = LuaQ.from(players)
    :sortBy(function(player) return player.role end)
    :thenBy(function(player) return player.name end)
```
