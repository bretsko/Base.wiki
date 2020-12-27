# afterEach(\_:)

Defines a closure to be run after each example in the current example
group. This closure is not run for pending or otherwise disabled examples.
An example group may contain an unlimited number of afterEach. They'll be
run in the order they're defined, but you shouldn't rely on that behavior.

``` swift
public func afterEach(_ closure: @escaping AfterExampleClosure)
```

## Parameters

  - closure: The closure to be run after each example.

# afterEach(\_:)

Identical to Quick.DSL.afterEach, except the closure is provided with
metadata on the example that the closure is being run after.

``` swift
public func afterEach(_ closure: @escaping AfterExampleWithMetadataClosure)
```
