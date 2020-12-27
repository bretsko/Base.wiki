# PredicateStatus

PredicateStatus is a trinary that indicates if a Predicate matches a given value or not

``` swift
public enum PredicateStatus
```

## Initializers

### `init(bool:)`

Converts a boolean to either .matches (if true) or .doesNotMatch (if false).

``` swift
public init(bool matches: Bool)
```

### `init(bool:)`

Converts a boolean to either .matches (if true) or .doesNotMatch (if false).

``` swift
public init(bool matches: Bool)
```

## Enumeration Cases

### `matches`

Matches indicates if the predicate / matcher passes with the given value

``` swift
case matches
```

For example, `equals(1)` returns `.matches` for `expect(1).to(equal(1))`.

### `doesNotMatch`

DoesNotMatch indicates if the predicate / matcher fails with the given value, but *would*
succeed if the expectation was inverted.

``` swift
case doesNotMatch
```

For example, `equals(2)` returns `.doesNotMatch` for `expect(1).toNot(equal(2))`.

### `fail`

Fail indicates the predicate will never satisfy with the given value in any case.
A perfect example is that most matchers fail whenever given `nil`.

``` swift
case fail
```

Using `equal(1)` fails both `expect(nil).to(equal(1))` and `expect(nil).toNot(equal(1))`.
Note: Predicate's `requireNonNil` property will also provide this feature mostly for free.
Your predicate will still need to guard against nils, but error messaging will be
handled for you.

### `matches`

Matches indicates if the predicate / matcher passes with the given value

``` swift
case matches
```

For example, `equals(1)` returns `.matches` for `expect(1).to(equal(1))`.

### `doesNotMatch`

DoesNotMatch indicates if the predicate / matcher fails with the given value, but *would*
succeed if the expectation was inverted.

``` swift
case doesNotMatch
```

For example, `equals(2)` returns `.doesNotMatch` for `expect(1).toNot(equal(2))`.

### `fail`

Fail indicates the predicate will never satisfy with the given value in any case.
A perfect example is that most matchers fail whenever given `nil`.

``` swift
case fail
```

Using `equal(1)` fails both `expect(nil).to(equal(1))` and `expect(nil).toNot(equal(1))`.
Note: Predicate's `requireNonNil` property will also provide this feature mostly for free.
Your predicate will still need to guard against nils, but error messaging will be
handled for you.

## Methods

### `toObjectiveC()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public func toObjectiveC() -> NMBPredicateStatus
```

</dd>
</dl>

### `toObjectiveC()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public func toObjectiveC() -> NMBPredicateStatus
```

</dd>
</dl>
