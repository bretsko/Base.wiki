# AssertionDispatcher

AssertionDispatcher allows multiple AssertionHandlers to receive
assertion messages.

``` swift
public class AssertionDispatcher: AssertionHandler
```

@warning Does not fully dispatch if one of the handlers raises an exception.
This is possible with XCTest-based assertion handlers.

## Inheritance

[`AssertionHandler`](/AssertionHandler), [`AssertionHandler`](/AssertionHandler), [`AssertionHandler`](/AssertionHandler), [`AssertionHandler`](/AssertionHandler)

## Initializers

### `init(handlers:)`

``` swift
public init(handlers: [AssertionHandler])
```

### `init(handlers:)`

``` swift
public init(handlers: [AssertionHandler])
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
