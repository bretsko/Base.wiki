# fit(\_:flags:file:line:closure:)

Use this to quickly focus an `it` closure, focusing the example.
If any examples in the test suite are focused, only those examples are executed.

``` swift
public func fit(_ description: String, flags: FilterFlags = [:], file: FileString = #file, line: UInt = #line, closure: @escaping () -> Void)
```
