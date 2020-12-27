# afterSuite(\_:)

Defines a closure to be run after all of the examples in the test suite.
You may define an unlimited number of these closures, but there is no
guarantee as to the order in which they're run.

``` swift
public func afterSuite(_ closure: @escaping AfterSuiteClosure)
```

If the test suite crashes before all examples are run, this closure
will not be executed.

## Parameters

  - closure: The closure to be run after all of the examples in the test suite.
