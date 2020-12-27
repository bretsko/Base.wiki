# equal(\_:)

A Nimble matcher that succeeds when the actual value is equal to the expected value.
Values can support equal by supporting the Equatable protocol.

``` swift
public func equal<T: Equatable>(_ expectedValue: T?) -> Predicate<T>
```

@see beCloseTo if you want to match imprecise types (eg - floats, doubles).

# equal(\_:)

A Nimble matcher allowing comparison of collection with optional type

``` swift
public func equal<T: Equatable>(_ expectedValue: [T?]) -> Predicate<[T?]>
```

# equal(\_:)

A Nimble matcher that succeeds when the actual set is equal to the expected set.

``` swift
public func equal<T>(_ expectedValue: Set<T>?) -> Predicate<Set<T>>
```

# equal(\_:)

A Nimble matcher that succeeds when the actual set is equal to the expected set.

``` swift
public func equal<T: Comparable>(_ expectedValue: Set<T>?) -> Predicate<Set<T>>
```

# equal(\_:)

A Nimble matcher that succeeds when the actual value is equal to the expected value.
Values can support equal by supporting the Equatable protocol.

``` swift
public func equal<T: Equatable>(_ expectedValue: T?) -> Predicate<T>
```

@see beCloseTo if you want to match imprecise types (eg - floats, doubles).

# equal(\_:)

A Nimble matcher allowing comparison of collection with optional type

``` swift
public func equal<T: Equatable>(_ expectedValue: [T?]) -> Predicate<[T?]>
```

# equal(\_:)

A Nimble matcher that succeeds when the actual set is equal to the expected set.

``` swift
public func equal<T>(_ expectedValue: Set<T>?) -> Predicate<Set<T>>
```

# equal(\_:)

A Nimble matcher that succeeds when the actual set is equal to the expected set.

``` swift
public func equal<T: Comparable>(_ expectedValue: Set<T>?) -> Predicate<Set<T>>
```
