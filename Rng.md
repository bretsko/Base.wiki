# Rng

Non contiguous range, which can be represented by index set or lower and upper bound
Lower and upper bound (from and to) can be equal, meaning the range can match single element

``` swift
public enum Rng
```

## Inheritance

[`HasDescrP`](/HasDescrP), [`HasMutIndexSetP`](/HasMutIndexSetP), `RngT`

## Initializers

### `init(_:_:)`

from and to can be equal -\> can match 1 unit

``` swift
init(_ from: Int, _ to: Int)
```

### `init(_:)`

``` swift
init(_ idxSet: Set<Int>)
```

### `init(_:)`

``` swift
init(_ indexes: [Int])
```

### `init(index:)`

``` swift
init(index: Int)
```

### `init(start:length:)`

crashes if start \< 0 or length \< 0

``` swift
init(start: Int = 0, length: Int)
```

### `init(_:)`

``` swift
init(_ rng: Range<Int>)
```

### `init(_:)`

can init with from...to

``` swift
init(_ rng: ClosedRange<Int>)
```

## Enumeration Cases

### `rng`

``` swift
case rng(from: Int, to: Int)
```

### `idxSet`

``` swift
case idxSet(: Set<Int>)
```

## Properties

### `idxSet`

interface for handling both indexes and idxSet

``` swift
var idxSet: Set<Int>
```

### `from`

``` swift
var from: Int
```

### `to`

``` swift
var to: Int
```

### `_range_from`

``` swift
var _range_from: Int?
```

### `_range_to`

``` swift
var _range_to: Int?
```

### `descr`

``` swift
var descr: Str
```

### `closedRange`

Swift ClosedRange

``` swift
var closedRange: ClosedRange<Int>
```

### `range`

Swift CountableRange (Range)

``` swift
var range: CountableRange<Int>
```

## Methods

### `isInRange(_:includingEnds:)`

``` swift
func isInRange(_ rng: Rng, includingEnds: Bool = true) -> Bool
```

### `isOutside(_:)`

``` swift
func isOutside(_ rng: Rng) -> Bool
```

### `contains(_:includingEnds:)`

``` swift
func contains(_ rng: Rng, includingEnds: Bool = true) -> Bool
```

### `range(withIdxsMoreThan:includingIt:)`

``` swift
func range(withIdxsMoreThan idx: Int, includingIt: Bool = false) -> Rng?
```

### `range(withIdxsLessThan:includingIt:)`

``` swift
func range(withIdxsLessThan idx: Int, includingIt: Bool = false) -> Rng?
```

### `range(from:to:includingBoth:)`

``` swift
func range(from idx1: Int, to idx2: Int, includingBoth: Bool = false) -> Rng?
```
