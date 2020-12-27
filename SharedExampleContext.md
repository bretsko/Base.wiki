# SharedExampleContext

A closure that, when evaluated, returns a dictionary of key-value
pairs that can be accessed from within a group of shared examples.

``` swift
public typealias SharedExampleContext = () -> [String: Any]
```
