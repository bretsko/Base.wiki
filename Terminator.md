# Terminator

Type used to define a terminator that ends a matching session.
A terminator can also be defined using a string literal.
Create a value using either .end, .suffix, or .anyString.

``` swift
public struct Terminator
```

## Inheritance

`ExpressibleByStringLiteral`

## Initializers

### `init(_:isSuffix:)`

``` swift
init(_ str: Str, isSuffix: Bool)
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral str: Str)
```

## Properties

### `string`

The string to use as a terminator when scanning a string.

``` swift
var string: Str
```

### `isSuffix`

Whether or not the terminator is required to be located
right at the end of the scanned string.

``` swift
var isSuffix: Bool
```

### `end`

Match the very end of a string.

``` swift
var end: Terminator
```

## Methods

### `suffix(_:)`

Match an ending prefix of a string.

``` swift
static func suffix(_ str: Str) -> Terminator
```

### `anyString(_:)`

Match against a string located anywhere within the scanned string.

``` swift
static func anyString(_ str: Str) -> Terminator
```
