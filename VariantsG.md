# VariantsG

Selectable Variants
selectedIndex is ignored by both Hashable and Equatable

``` swift
public struct VariantsG<T: Hashable>: Hashable
```

## Inheritance

`Hashable`

## Initializers

### `init(_:selectedIndex:)`

``` swift
init(_ variants: [T], selectedIndex: Int? = nil)
```

## Properties

### `variants`

``` swift
var variants: [T]
```

### `selectedIndex`

``` swift
var selectedIndex: Int?
```

### `selectedVar`

if correct index is set, returns variants\[i\]

``` swift
var selectedVar: T?
```

### `isEmpty`

``` swift
var isEmpty: Bool
```

### `count`

``` swift
var count: Int
```

## Methods

### `select(index:)`

returns true if operation succeeded

``` swift
@discardableResult mutating func select(index: Int) -> Bool
```

### `select(_:)`

returns true if operation succeeded, selects the first match in the list if there are many

``` swift
@discardableResult mutating func select(_ variant: T) -> Bool
```

### `deselect(_:)`

selectedIndex = nil

``` swift
mutating func deselect(_ idx: Int)
```

### `has(_:)`

contains

``` swift
func has(_ variant: T) -> Bool
```

### `==(lhs:rhs:)`

``` swift
static func ==(lhs: Self, rhs: Self) -> Bool
```

### `hash(into:)`

``` swift
func hash(into hasher: inout Hasher)
```

### `isValid(index:)`

``` swift
private func isValid(index: Int) -> Bool
```
