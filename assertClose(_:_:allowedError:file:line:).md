# assertClose(\_:\_:allowedError:file:line:)

``` swift
@discardableResult public func assertClose<T>(_ expected: TestLiteralType, _ observed: T, allowedError: T = 16, file: StaticString = #file, line: UInt = #line) -> T where T: BinaryFloatingPoint
```
