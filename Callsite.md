# Callsite

An object encapsulating the file and line number at which
a particular example is defined.

``` swift
final public class Callsite: _CallsiteBase
```

## Inheritance

[`_CallsiteBase`](/_CallsiteBase), [`_CallsiteBase`](/_CallsiteBase)

## Properties

### `file`

The absolute path of the file in which an example is defined.

``` swift
let file: FileString
```

### `line`

The line number on which an example is defined.

``` swift
let line: UInt
```

## Methods

### `==(lhs:rhs:)`

Returns a boolean indicating whether two Callsite objects are equal.
If two callsites are in the same file and on the same line, they must be equal.

``` swift
@nonobjc public static func ==(lhs: Callsite, rhs: Callsite) -> Bool
```
