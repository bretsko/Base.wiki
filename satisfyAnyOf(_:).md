# satisfyAnyOf(\_:)

A Nimble matcher that succeeds when the actual value matches with any of the matchers
provided in the variable list of matchers.

``` swift
public func satisfyAnyOf<T>(_ predicates: Predicate<T>) -> Predicate<T>
```

# satisfyAnyOf(\_:)

A Nimble matcher that succeeds when the actual value matches with any of the matchers
provided in the variable list of matchers.

``` swift
public func satisfyAnyOf<T, U>(_ matchers: U) -> Predicate<T> where U: Matcher, U.ValueType == T
```

# satisfyAnyOf(\_:)

A Nimble matcher that succeeds when the actual value matches with any of the matchers
provided in the variable list of matchers.

``` swift
public func satisfyAnyOf<T>(_ predicates: Predicate<T>) -> Predicate<T>
```

# satisfyAnyOf(\_:)

A Nimble matcher that succeeds when the actual value matches with any of the matchers
provided in the variable list of matchers.

``` swift
public func satisfyAnyOf<T, U>(_ matchers: U) -> Predicate<T> where U: Matcher, U.ValueType == T
```
