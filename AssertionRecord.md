# AssertionRecord

A data structure that stores information about an assertion when
AssertionRecorder is set as the Nimble assertion handler.

``` swift
public struct AssertionRecord: CustomStringConvertible
```

@see AssertionRecorder
@see AssertionHandler

## Inheritance

`CustomStringConvertible`, `CustomStringConvertible`

## Properties

### `success`

Whether the assertion succeeded or failed

``` swift
let success: Bool
```

### `message`

The failure message the assertion would display on failure.

``` swift
let message: FailureMessage
```

### `location`

The source location the expectation occurred on.

``` swift
let location: SourceLocation
```

### `description`

``` swift
var description: String
```

### `success`

Whether the assertion succeeded or failed

``` swift
let success: Bool
```

### `message`

The failure message the assertion would display on failure.

``` swift
let message: FailureMessage
```

### `location`

The source location the expectation occurred on.

``` swift
let location: SourceLocation
```

### `description`

``` swift
var description: String
```
