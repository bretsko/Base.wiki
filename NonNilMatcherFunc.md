# NonNilMatcherFunc

DEPRECATED:​ A convenience API to build matchers that don't need special negation
behavior. The toNot() behavior is the negation of to().

``` swift
public struct NonNilMatcherFunc<T>: Matcher
```

Unlike MatcherFunc, this will always fail if an expectation contains nil.
This applies regardless of using to() or toNot().

You may use this when implementing your own custom matchers.

Use the Matcher protocol instead of this type to accept custom matchers as
input parameters.
@see allPass for an example that uses accepts other matchers as input.

## Inheritance

[`Matcher`](/Matcher), [`Matcher`](/Matcher), [`Matcher`](/Matcher), [`Matcher`](/Matcher)

## Initializers

### `init(_:)`

``` swift
public init(_ matcher: @escaping (Expression<T>, FailureMessage) throws -> Bool)
```

### `init(_:)`

``` swift
public init(_ matcher: @escaping (Expression<T>, FailureMessage) throws -> Bool)
```

## Properties

### `matcher`

``` swift
let matcher: (Expression<T>, FailureMessage) throws -> Bool
```

### `predicate`

Compatibility layer to new Matcher API. Converts an old-style matcher to a new one.
Note:​ You should definitely spend the time to convert to the new api as soon as possible
since this struct type is deprecated.

``` swift
var predicate: Predicate<T>
```

### `matcher`

``` swift
let matcher: (Expression<T>, FailureMessage) throws -> Bool
```

### `predicate`

Compatibility layer to new Matcher API. Converts an old-style matcher to a new one.
Note:​ You should definitely spend the time to convert to the new api as soon as possible
since this struct type is deprecated.

``` swift
var predicate: Predicate<T>
```

## Methods

### `matches(_:failureMessage:)`

``` swift
public func matches(_ actualExpression: Expression<T>, failureMessage: FailureMessage) throws -> Bool
```

### `doesNotMatch(_:failureMessage:)`

``` swift
public func doesNotMatch(_ actualExpression: Expression<T>, failureMessage: FailureMessage) throws -> Bool
```

### `matches(_:failureMessage:)`

``` swift
public func matches(_ actualExpression: Expression<T>, failureMessage: FailureMessage) throws -> Bool
```

### `doesNotMatch(_:failureMessage:)`

``` swift
public func doesNotMatch(_ actualExpression: Expression<T>, failureMessage: FailureMessage) throws -> Bool
```
