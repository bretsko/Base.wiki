# beforeSuite(\_:)

Defines a closure to be run prior to any examples in the test suite.
You may define an unlimited number of these closures, but there is no
guarantee as to the order in which they're run.

``` swift
public func beforeSuite(_ closure: @escaping BeforeSuiteClosure)
```

If the test suite crashes before the first example is run, this closure
will not be executed.

## Parameters

  - closure: The closure to be run prior to any examples in the test suite.
