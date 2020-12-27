# ForgivingSearchFilter

``` swift
public class ForgivingSearchFilter<T>
```

## Initializers

### `init(by:)`

``` swift
public init(by property: KeyPath<T, Str>)
```

## Properties

### `searchString`

``` swift
var searchString: Str?
```

## Methods

### `filter(_:)`

``` swift
func filter(_ items: [T]) -> [T]
```

### `normalize(searchString:)`

``` swift
private func normalize(searchString: Str) -> Str?
```
