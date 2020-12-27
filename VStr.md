# VStr

Str Variants model represents cases which can be regarded equivalent
Each string in nested enums are considered equal in most cases

``` swift
public enum VStr
```

## Inheritance

`Hashable`, [`VStrT`](/VStrT)

## Initializers

### `init(_:)`

``` swift
init(_ strs: Set<Str>)
```

### `init(_:)`

``` swift
init(_ strs: [Str])
```

### `init(_:)`

``` swift
init(_ str: Str)
```

## Enumeration Cases

### `strs`

``` swift
case strs(: Set<Str>)
```

### `person`

``` swift
case person(: SVPerson)
```

## Properties

### `caseVariants`

all varinats for current case

``` swift
var caseVariants: Set<Str>
```

### `strSet`

caseVariants

``` swift
var strSet: Set<Str>
```

### `randCaseVariant`

random variant for current case (not from allVariants\!)

``` swift
var randCaseVariant: Str!
```

### `child`

``` swift
var child: VStrEnumP?
```

### `allSKeys`

``` swift
var allSKeys: Set<Str>
```

### `allVariants`

``` swift
var allVariants: Set<Str>
```

### `allChildVStrTypes`

``` swift
var allChildVStrTypes: [VStrEnumP.Type]
```

### `descr`

``` swift
var descr: Str
```

## Methods

### `hash(into:)`

``` swift
func hash(into hasher: inout Hasher)
```

### `==(lhs:rhs:)`

``` swift
static func ==(lhs: Self, rhs: Self) -> Bool
```
