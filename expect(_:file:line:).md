# expect(\_:file:line:)

Make an expectation on a given actual value. The value given is lazily evaluated.

``` swift
public func expect<T>(_ expression: @autoclosure @escaping () throws -> T?, file: FileString = #file, line: UInt = #line) -> Expectation<T>
```

# expect(\_:file:line:)

Make an expectation on a given actual value. The value given is lazily evaluated.

``` swift
public func expect<T>(_ expression: @autoclosure @escaping () throws -> T?, file: FileString = #file, line: UInt = #line) -> Expectation<T>
```
