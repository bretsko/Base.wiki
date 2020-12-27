# PredicateResult

The value that a Predicates return to describe if the given (actual) value matches the
predicate.

``` swift
public struct PredicateResult
```

## Initializers

### `init(status:message:)`

Constructs a new PredicateResult with a given status and error message

``` swift
public init(status: PredicateStatus, message: ExpectationMessage)
```

### `init(bool:message:)`

Shorthand to PredicateResult(status:​ PredicateStatus(bool:​ bool), message:​ message)

``` swift
public init(bool: Bool, message: ExpectationMessage)
```

### `init(status:message:)`

Constructs a new PredicateResult with a given status and error message

``` swift
public init(status: PredicateStatus, message: ExpectationMessage)
```

### `init(bool:message:)`

Shorthand to PredicateResult(status:​ PredicateStatus(bool:​ bool), message:​ message)

``` swift
public init(bool: Bool, message: ExpectationMessage)
```

## Properties

### `status`

Status indicates if the predicate matches, does not match, or fails.

``` swift
var status: PredicateStatus
```

### `message`

The error message that can be displayed if it does not match

``` swift
var message: ExpectationMessage
```

### `status`

Status indicates if the predicate matches, does not match, or fails.

``` swift
var status: PredicateStatus
```

### `message`

The error message that can be displayed if it does not match

``` swift
var message: ExpectationMessage
```

## Methods

### `toBoolean(expectation:)`

Converts the result to a boolean based on what the expectation intended

``` swift
public func toBoolean(expectation style: ExpectationStyle) -> Bool
```

### `toObjectiveC()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public func toObjectiveC() -> NMBPredicateResult
```

</dd>
</dl>

### `toBoolean(expectation:)`

Converts the result to a boolean based on what the expectation intended

``` swift
public func toBoolean(expectation style: ExpectationStyle) -> Bool
```

### `toObjectiveC()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public func toObjectiveC() -> NMBPredicateResult
```

</dd>
</dl>
