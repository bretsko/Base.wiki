# withAssertionHandler(\_:file:line:closure:)

Allows you to temporarily replace the current Nimble assertion handler with
the one provided for the scope of the closure.

``` swift
public func withAssertionHandler(_ tempAssertionHandler: AssertionHandler, file: FileString = #file, line: UInt = #line, closure: () throws -> Void)
```

Once the closure finishes, then the original Nimble assertion handler is restored.

@see AssertionHandler

# withAssertionHandler(\_:file:line:closure:)

Allows you to temporarily replace the current Nimble assertion handler with
the one provided for the scope of the closure.

``` swift
public func withAssertionHandler(_ tempAssertionHandler: AssertionHandler, file: FileString = #file, line: UInt = #line, closure: () throws -> Void)
```

Once the closure finishes, then the original Nimble assertion handler is restored.

@see AssertionHandler
