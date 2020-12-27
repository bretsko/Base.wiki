# AssertionRecorder

An AssertionHandler that silently records assertions that Nimble makes.
This is useful for testing failure messages for matchers.

``` swift
public class AssertionRecorder: AssertionHandler
```

@see AssertionHandler

## Inheritance

[`AssertionHandler`](/AssertionHandler), [`AssertionHandler`](/AssertionHandler), [`AssertionHandler`](/AssertionHandler), [`AssertionHandler`](/AssertionHandler)

## Initializers

### `init()`

``` swift
public init()
```

### `init()`

``` swift
public init()
```

## Properties

### `assertions`

All the assertions that were captured by this recorder

``` swift
var assertions
```

### `assertions`

All the assertions that were captured by this recorder

``` swift
var assertions
```

## Methods

### `assert(_:message:location:)`

``` swift
public func assert(_ assertion: Bool, message: FailureMessage, location: SourceLocation)
```

### `assert(_:message:location:)`

``` swift
public func assert(_ assertion: Bool, message: FailureMessage, location: SourceLocation)
```
