# ExampleMetadata

A class that encapsulates information about an example,
including the index at which the example was executed, as
well as the example itself.

``` swift
final public class ExampleMetadata: _ExampleMetadataBase
```

## Inheritance

[`_ExampleMetadataBase`](/_ExampleMetadataBase), [`_ExampleMetadataBase`](/_ExampleMetadataBase)

## Properties

### `example`

The example for which this metadata was collected.

``` swift
let example: Example
```

### `exampleIndex`

The index at which this example was executed in the
test suite.

``` swift
let exampleIndex: Int
```
