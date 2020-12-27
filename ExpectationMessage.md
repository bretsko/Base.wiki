# ExpectationMessage

``` swift
public indirect enum ExpectationMessage
```

## Enumeration Cases

### `expectedActualValueTo`

includes actual value in output ("expected to <message>, got <actual>")

``` swift
case expectedActualValueTo(: /* message: */ String)
```

### `expectedCustomValueTo`

uses a custom actual value string in output ("expected to <message>, got <actual>")

``` swift
case expectedCustomValueTo(: /* message: */ String, : /* actual: */ String)
```

### `expectedTo`

excludes actual value in output ("expected to <message>")

``` swift
case expectedTo(: /* message: */ String)
```

### `fail`

allows any free-form message ("<message>")

``` swift
case fail(: /* message: */ String)
```

### `prepends`

Not Fully Implemented Yet.

``` swift
case prepends(: /* Prepended Message */ String, : ExpectationMessage)
```

### `appends`

appends after an existing message ("<expectation> (use beNil() to match nils)")

``` swift
case appends(: ExpectationMessage, : /* Appended Message */ String)
```

### `details`

provides long-form multi-line explainations ("<expectation>\\n\\n<string>")

``` swift
case details(: ExpectationMessage, : String)
```

### `expectedActualValueTo`

includes actual value in output ("expected to <message>, got <actual>")

``` swift
case expectedActualValueTo(: /* message: */ String)
```

### `expectedCustomValueTo`

uses a custom actual value string in output ("expected to <message>, got <actual>")

``` swift
case expectedCustomValueTo(: /* message: */ String, : /* actual: */ String)
```

### `expectedTo`

excludes actual value in output ("expected to <message>")

``` swift
case expectedTo(: /* message: */ String)
```

### `fail`

allows any free-form message ("<message>")

``` swift
case fail(: /* message: */ String)
```

### `prepends`

Not Fully Implemented Yet.

``` swift
case prepends(: /* Prepended Message */ String, : ExpectationMessage)
```

### `appends`

appends after an existing message ("<expectation> (use beNil() to match nils)")

``` swift
case appends(: ExpectationMessage, : /* Appended Message */ String)
```

### `details`

provides long-form multi-line explainations ("<expectation>\\n\\n<string>")

``` swift
case details(: ExpectationMessage, : String)
```

## Properties

### `expectedMessage`

Returns the smallest message after the "expected to" string that summarizes the error.

``` swift
var expectedMessage: String
```

Returns the message part from ExpectationMessage, ignoring all .appends and .details.

### `expectedMessage`

Returns the smallest message after the "expected to" string that summarizes the error.

``` swift
var expectedMessage: String
```

Returns the message part from ExpectationMessage, ignoring all .appends and .details.

## Methods

### `appended(message:)`

Appends a message after the primary expectation message

``` swift
public func appended(message: String) -> ExpectationMessage
```

### `appendedBeNilHint()`

Appends a message hinting to use beNil() for when the actual value given was nil.

``` swift
public func appendedBeNilHint() -> ExpectationMessage
```

### `appended(details:)`

Appends a detailed (aka - multiline) message after the primary expectation message
Detailed messages will be placed after .appended(message:​) calls.

``` swift
public func appended(details: String) -> ExpectationMessage
```

### `replacedExpectation(_:)`

Replaces a primary expectation with one returned by f. Preserves all composite expectations
that were built upon it (aka - all appended(message:​) and appended(details:​).

``` swift
public func replacedExpectation(_ f: @escaping (ExpectationMessage) -> ExpectationMessage) -> ExpectationMessage
```

### `wrappedExpectation(before:after:)`

Wraps a primary expectation with text before and after it.
Alias to prepended(message:​ before).appended(message:​ after)

``` swift
public func wrappedExpectation(before: String, after: String) -> ExpectationMessage
```

### `prepended(expectation:)`

Prepends a message by modifying the primary expectation

``` swift
public func prepended(expectation message: String) -> ExpectationMessage
```

### `toString(actual:expected:to:)`

Converts the tree of ExpectationMessages into a final built string.

``` swift
public func toString(actual: String, expected: String = "expected", to: String = "to") -> String
```

### `appended(message:)`

Appends a message after the primary expectation message

``` swift
public func appended(message: String) -> ExpectationMessage
```

### `appendedBeNilHint()`

Appends a message hinting to use beNil() for when the actual value given was nil.

``` swift
public func appendedBeNilHint() -> ExpectationMessage
```

### `appended(details:)`

Appends a detailed (aka - multiline) message after the primary expectation message
Detailed messages will be placed after .appended(message:​) calls.

``` swift
public func appended(details: String) -> ExpectationMessage
```

### `replacedExpectation(_:)`

Replaces a primary expectation with one returned by f. Preserves all composite expectations
that were built upon it (aka - all appended(message:​) and appended(details:​).

``` swift
public func replacedExpectation(_ f: @escaping (ExpectationMessage) -> ExpectationMessage) -> ExpectationMessage
```

### `wrappedExpectation(before:after:)`

Wraps a primary expectation with text before and after it.
Alias to prepended(message:​ before).appended(message:​ after)

``` swift
public func wrappedExpectation(before: String, after: String) -> ExpectationMessage
```

### `prepended(expectation:)`

Prepends a message by modifying the primary expectation

``` swift
public func prepended(expectation message: String) -> ExpectationMessage
```

### `toString(actual:expected:to:)`

Converts the tree of ExpectationMessages into a final built string.

``` swift
public func toString(actual: String, expected: String = "expected", to: String = "to") -> String
```
