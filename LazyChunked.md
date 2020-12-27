# LazyChunked

``` swift
public struct LazyChunked<Base: Collection>
```

## Inheritance

`BidirectionalCollection`, `LazyCollectionProtocol`

## Properties

### `base`

The collection that this instance provides a view onto.

``` swift
let base: Base
```

### `startIndex`

``` swift
var startIndex: Index
```

### `endIndex`

``` swift
var endIndex: Index
```

## Methods

### `index(after:)`

``` swift
@inlinable public func index(after i: Index) -> Index
```
