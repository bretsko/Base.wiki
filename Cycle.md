# Cycle

A collection wrapper that repeats the elements of a base collection.

``` swift
public struct Cycle<Base: Collection>
```

## Inheritance

`Sequence`

## Properties

### `base`

The collection to repeat.

``` swift
let base: Base
```

## Methods

### `makeIterator()`

``` swift
public func makeIterator() -> Iterator
```
