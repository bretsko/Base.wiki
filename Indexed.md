# Indexed

A collection wrapper that iterates over the indices and elements of a
collection together.

``` swift
public struct Indexed<Base: Collection>
```

## Inheritance

`BidirectionalCollection`, `Collection`

## Nested Type Aliases

### `Element`

The element type for an `Indexed` collection.

``` swift
public typealias Element = (index: Base.Index, element: Base.Element)
```

## Properties

### `base`

The base collection.

``` swift
let base: Base
```

### `startIndex`

``` swift
var startIndex: Base.Index
```

### `endIndex`

``` swift
var endIndex: Base.Index
```

## Methods

### `index(after:)`

``` swift
@inlinable public func index(after i: Base.Index) -> Base.Index
```

### `index(_:offsetBy:)`

``` swift
@inlinable public func index(_ i: Base.Index, offsetBy distance: Int) -> Base.Index
```

### `index(_:offsetBy:limitedBy:)`

``` swift
@inlinable public func index(_ i: Base.Index, offsetBy distance: Int, limitedBy limit: Base.Index) -> Base.Index?
```

### `distance(from:to:)`

``` swift
@inlinable public func distance(from start: Base.Index, to end: Base.Index) -> Int
```
