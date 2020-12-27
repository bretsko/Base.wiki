# BeforeExampleWithMetadataClosure

A closure executed before an example is run. The closure is given example metadata,
which contains information about the example that is about to be run.

``` swift
public typealias BeforeExampleWithMetadataClosure = (_ exampleMetadata: ExampleMetadata) -> Void
```
