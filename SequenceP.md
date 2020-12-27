# SequenceP

or ArrayP

``` swift
public protocol SequenceP: ListP, ReversibleP
```

## Inheritance

[`ReversibleP`](/ReversibleP), [`ListP`](/ListP)

## Requirements

### contains(\_:​)

``` swift
func contains(_ other: Self) -> Bool
```

### has(suffix:​)

``` swift
func has(suffix other: Self) -> Bool
```

### has(prefix:​)

``` swift
func has(prefix other: Self) -> Bool
```
