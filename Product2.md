# Product2

A sequence that represents the product of two sequence's elements.

``` swift
public struct Product2<Base1: Sequence, Base2: Collection>
```

## Inheritance

`BidirectionalCollection`, `Collection`, `Sequence`

## Properties

### `base1`

The outer sequence in the product.

``` swift
let base1: Base1
```

### `base2`

The inner sequence in the product.

``` swift
let base2: Base2
```

## Methods

### `makeIterator()`

``` swift
public func makeIterator() -> Iterator
```
