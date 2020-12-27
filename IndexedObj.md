# IndexedObj

Hashable and Equatable with indexes

``` swift
public struct IndexedObj<T: CustomStringConvertible>: IndexedObjT, CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`, [`IndexedObjT`](/IndexedObjT)

## Initializers

### `init(idx:_:)`

``` swift
init(idx: Int, _ obj: T)
```

## Properties

### `idx`

``` swift
var idx: Int
```

### `obj`

``` swift
var obj: T
```

### `description`

``` swift
var description: Str
```

## Methods

### `==(lhs:rhs:)`

``` swift
static func ==(lhs: Self, rhs: Self) -> Bool
```
