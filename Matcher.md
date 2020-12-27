# Matcher

Type used to define a custom string scanning matcher,
which gets all substrings that appear between a set of
identifiers and terminators passed to its handler.

``` swift
public struct Matcher
```

## Nested Type Aliases

### `Handler`

Closure type used to define a handler for a matcher. When
a match is found, the handler is passed the substring that
was matched, as well as the rng containing the match plus
the identifier and terminator that the match is located between.

``` swift
public typealias Handler = (Substr, ClosedRange<StrIdx>) -> Void
```

## Properties

### `identifiers`

The identifiers to look for when scanning. When any
of the identifiers are found, a matching session begins.

``` swift
var identifiers: [Identifier]
```

### `terminators`

The terminators that end a matching session, causing the
substring between any of the found terminators and the
identifier that started the session to be passed to the
matcher's handler.

``` swift
var terminators: [Terminator]
```

### `allowMultipleMatches`

Whether this matcher should be allowed to handle multiple
matches, or if it's single-use only. Default value:​ true.

``` swift
var allowMultipleMatches: Bool
```

### `handler`

The handler to be called when a match was found. A match
is considered found when a substring appears between any
of the matcher's identifiers and its terminators.

``` swift
var handler: Handler
```

## Requirements

### matches(\_:​failureMessage:​)

``` swift
func matches(_ actualExpression: Expression<ValueType>, failureMessage: FailureMessage) throws -> Bool
```

### doesNotMatch(\_:​failureMessage:​)

``` swift
func doesNotMatch(_ actualExpression: Expression<ValueType>, failureMessage: FailureMessage) throws -> Bool
```

### matches(\_:​failureMessage:​)

``` swift
func matches(_ actualExpression: Expression<ValueType>, failureMessage: FailureMessage) throws -> Bool
```

### doesNotMatch(\_:​failureMessage:​)

``` swift
func doesNotMatch(_ actualExpression: Expression<ValueType>, failureMessage: FailureMessage) throws -> Bool
```
