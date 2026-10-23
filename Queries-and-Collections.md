# Queries and Collections

Query and conversion methods can be called on an `Enumerable`. Some methods,
such as `count`, `contains`, and `sequenceEquals`, also accept ordinary
iterables.

## Search and compare

- `indexOf(item, comparer?)` returns the 1-based position of the first match,
  or `-1` when there is no match.
- `contains(item, comparer?)` reports whether a value matches.
- `sequenceEquals(other, comparer?)` compares two sequences in order. A custom
  comparer must return `true` for equal values.
- `elementAt(index)` returns the value at a 1-based index and errors when it is
  out of range.
- `elementAtOrDefault(index, defaultValue?)` returns the value or the supplied
  default.

Comparers receive `(value, item)` for `indexOf` and `contains`, and
`(valueFromThis, valueFromOther)` for `sequenceEquals`.

## First, last, and single

- `first(predicate?)` returns the first value, or errors if there is no match.
- `firstOrDefault(predicate?, defaultValue?)` returns the first value or the
  default. Pass `nil` as the predicate when supplying only a default value.
- `last(predicate?)` returns the last value, or errors if there is no match.
- `lastOrDefault(predicate?, defaultValue?)` returns the last value or the
  default. Pass `nil` as the predicate when supplying only a default value.
- `single(predicate?)` returns the only matching value and errors if there are
  zero or multiple matches.
- `singleOrDefault(predicate?, defaultValue?)` returns the only matching value,
  returns the default if there are no matches, and errors if there are multiple
  matches.

Predicates receive `(value, sourceKey)` and must return `true` to match.

## Counts and conditions

- `count(predicate?)` returns the number of values, optionally counting only
  values for which the predicate returns `true`. `length`, `lengthBy`, and
  `countBy` are aliases.
- `any(predicate?)` checks whether the input has any values, or any matching
  values when a predicate is supplied.
- `all(predicate)` returns `false` if the predicate returns `false` for any
  value; otherwise it returns `true`.

## Aggregates and arithmetic

- `aggregate(func, seed?, resultSelector?)` folds values into an accumulator.
  The accumulator function receives `(accumulator, nextValue)`.
- `sum(selector?)` returns the sum of values or selected values.
- `max(selector?)` and `min(selector?)` return the extreme value, or the
  original item with the extreme selected value.

## Convert to tables

- `toTable()` collects values into an array.
- `toSet(keySelector?)` creates a table whose selected keys map to `true`.
- `toLookup(keySelector, elementSelector?)` groups selected elements into
  arrays under selected keys.
- `toMap(keySelector?, elementSelector?)` creates a key/value table.
- `deepCopy(value)` creates a recursive copy of a table.

Aliases: `toDictionary` is `toMap`, and `toMultimap` is `toLookup`.

Collection selector callbacks receive `(value, sourceKey)`. Lua table keys
cannot be `nil`; `toLookup` explicitly errors if its key selector returns nil.
The keys yielded by `pairs` for dictionary-like tables have no guaranteed
iteration order.

## Iteration callbacks

- `foreach(func)` calls `func(value)` for every value. `each` and `for_each`
  are aliases.
- `ipairs()` and `pairs()` return an iterator, state, and initial index for a
  generic-for loop. For example:

```lua
for index, value in values:ipairs() do
    print(index, value)
end
```

Use these explicit methods for portability when the Lua runtime does not honor
`__ipairs` or `__pairs` metamethods on the `Enumerable`.

## Aliases

The API also provides these direct aliases:

| Alias | Canonical method |
| --- | --- |
| `from` | `create` |
| `select` | `map` |
| `selectMany` | `flatMap` |
| `distinct` | `unique` |
| `except` | `difference` |
| `order` | `sort` |
| `orderDecending` | `sortDescending` |
| `orderBy` | `sortBy` |
| `orderByDecending` | `sortByDescending` |
| `each`, `for_each` | `foreach` |
| `length`, `lengthBy`, `countBy` | `count` |
| `has` | `contains` |
| `fold`, `reduce` | `aggregate` |
| `toDictionary` | `toMap` |
| `toMultimap` | `toLookup` |
