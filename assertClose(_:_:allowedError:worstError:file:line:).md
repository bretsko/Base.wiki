# assertClose(\_:\_:allowedError:worstError:file:line:)

``` swift
public func assertClose<T>(_ expected: TestLiteralType, _ observed: T, allowedError: T = 16, worstError: inout T, file: StaticString = #file, line: UInt = #line) where T: BinaryFloatingPoint
```
