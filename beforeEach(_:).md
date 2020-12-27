# beforeEach(\_:)

Defines a closure to be run prior to each example in the current example
group. This closure is not run for pending or otherwise disabled examples.
An example group may contain an unlimited number of beforeEach. They'll be
run in the order they're defined, but you shouldn't rely on that behavior.

``` swift
public func beforeEach(_ closure: @escaping BeforeExampleClosure)
```

## Parameters

  - closure: The closure to be run prior to each example.

# beforeEach(\_:)

Identical to Quick.DSL.beforeEach, except the closure is provided with
metadata on the example that the closure is being run prior to.

``` swift
public func beforeEach(_ closure: @escaping BeforeExampleWithMetadataClosure)
```
