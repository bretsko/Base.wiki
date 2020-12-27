# Identifier

Type used to define an identifier to scan for within a string.
An identifier can also be defined using a string literal.
Create a value using either .start, .prefix, or .anyString.

``` swift
public struct Identifier
```

## Inheritance

`ExpressibleByStringLiteral`

## Initializers

### `init(_:isPrefix:)`

``` swift
init(_ str: Str, isPrefix: Bool)
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral str: Str)
```

## Properties

### `string`

The string to scan for within a string.

``` swift
var string: Str
```

### `isPrefix`

Whether or not the identifier is required to be located
right at the start of the scanned string.

``` swift
var isPrefix: Bool
```

### `start`

Match the very start of a string.

``` swift
var start: Identifier
```

## Methods

### `prefix(_:)`

Match a starting prefix of a string.

``` swift
static func prefix(_ str: Str) -> Identifier
```

### `anyString(_:)`

Match against a string located anywhere within the scanned string.

``` swift
static func anyString(_ str: Str) -> Identifier
```
