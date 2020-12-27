# FailureMessage

Encapsulates the failure message that matchers can report to the end user.

``` swift
public class FailureMessage: NSObject
```

This is shared state between Nimble and matchers that mutate this value.

## Inheritance

`NSObject`, `NSObject`

## Initializers

### `init()`

``` swift
public override init()
```

### `init(stringValue:)`

``` swift
public init(stringValue: String)
```

### `init()`

``` swift
public override init()
```

### `init(stringValue:)`

``` swift
public init(stringValue: String)
```

## Properties

### `expected`

``` swift
var expected: String = "expected"
```

### `actualValue`

``` swift
var actualValue: String? = ""
```

### `to`

``` swift
var to: String = "to"
```

### `postfixMessage`

``` swift
var postfixMessage: String = "match"
```

### `postfixActual`

``` swift
var postfixActual: String = ""
```

### `extendedMessage`

An optional message that will be appended as a new line and provides additional details
about the failure. This message will only be visible in the issue navigator / in logs but
not directly in the source editor since only a single line is presented there.

``` swift
var extendedMessage: String?
```

### `userDescription`

``` swift
var userDescription: String?
```

### `stringValue`

``` swift
var stringValue: String
```

### `expected`

``` swift
var expected: String = "expected"
```

### `actualValue`

``` swift
var actualValue: String? = ""
```

### `to`

``` swift
var to: String = "to"
```

### `postfixMessage`

``` swift
var postfixMessage: String = "match"
```

### `postfixActual`

``` swift
var postfixActual: String = ""
```

### `extendedMessage`

An optional message that will be appended as a new line and provides additional details
about the failure. This message will only be visible in the issue navigator / in logs but
not directly in the source editor since only a single line is presented there.

``` swift
var extendedMessage: String?
```

### `userDescription`

``` swift
var userDescription: String?
```

### `stringValue`

``` swift
var stringValue: String
```
