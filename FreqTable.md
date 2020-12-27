# FreqTable

Data structure to retrieve random values with their frequency taken into account.

``` swift
public struct FreqTable<T>
```

## Initializers

### `init(values:_:)`

Creates a new FrequencyTable instance with values and their frequencies provided.

``` swift
init(values: [T], _ freqClosure: (T) -> Int)
```

#### Parameters

  - values: An array full of values to be saved into the frequency table.
  - freqClosure: The closure to specify the frequency for a specific value.

## Properties

### `randItem`

returns a random value taking frequencies into account or nil if values empty

``` swift
var randItem: T?
```

## Methods

### `randArray(size:)`

Returns an array of random values taking frequencies into account or nil if values empty.

``` swift
func randArray(size: Int) -> [T]?
```

#### Parameters

  - size: The size of the resulting array of random values.

#### Returns

An array of random values or nil if values empty.
