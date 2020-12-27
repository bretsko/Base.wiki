# BoolSetPair

``` swift
public struct BoolSetPair<T: Hashable>: Hashable
```

## Inheritance

`Hashable`

## Initializers

### `init(trues:falses:)`

``` swift
public init(trues: Set<T> = Set<T>(), falses: Set<T> = Set<T>())
```

### `init(trues:falses:)`

``` swift
init(trues: [T] = [], falses: [T] = [])
```

## Properties

### `trues`

``` swift
var trues: Set<T>
```

### `falses`

``` swift
var falses: Set<T>
```

### `hasTrues`

``` swift
var hasTrues: Bool
```

### `hasFalses`

``` swift
var hasFalses: Bool
```
