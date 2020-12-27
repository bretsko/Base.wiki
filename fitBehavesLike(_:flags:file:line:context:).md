# fitBehavesLike(\_:flags:file:line:context:)

Use this to quickly focus on `itBehavesLike` closure.

``` swift
public func fitBehavesLike<C>(_ behavior: Behavior<C>.Type, flags: FilterFlags = [:], file: FileString = #file, line: UInt = #line, context: @escaping () -> C)
```
