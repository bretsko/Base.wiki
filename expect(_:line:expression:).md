# expect(\_:line:expression:)

Make an expectation on a given actual value. The closure is lazily invoked.

``` swift
public func expect<T>(_ file: FileString = #file, line: UInt = #line, expression: @escaping () throws -> T?) -> Expectation<T>
```

# expect(\_:line:expression:)

Make an expectation on a given actual value. The closure is lazily invoked.

``` swift
public func expect<T>(_ file: FileString = #file, line: UInt = #line, expression: @escaping () throws -> T?) -> Expectation<T>
```
