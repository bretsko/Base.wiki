# Chain2

A concatenation of two sequences with the same element type.

``` swift
public struct Chain2<Base1: Sequence, Base2: Sequence> where Base1.Element == Base2.Element
```

## Inheritance

`BidirectionalCollection`, `Collection`, `Sequence`

## Properties

### `base1`

The first sequence in this chain.

``` swift
let base1: Base1
```

### `base2`

The second sequence in this chain.

``` swift
let base2: Base2
```

## Methods

### `makeIterator()`

``` swift
@inlinable public func makeIterator() -> Iterator
```
