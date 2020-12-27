# ComparableT

``` swift
public protocol ComparableT
```

## Requirements

### compare(with:​)

returns score (0-1) by how many percent other is different
0.5 - means 50/50, more than 0.5 - can consider similar

``` swift
func compare(with other: Self) -> Double
```
