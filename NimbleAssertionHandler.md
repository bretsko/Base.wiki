# NimbleAssertionHandler

Global backing interface for assertions that Nimble creates.
Defaults to a private test handler that passes through to XCTest.

``` swift
var NimbleAssertionHandler: AssertionHandler
```

If XCTest is not available, you must assign your own assertion handler
before using any matchers, otherwise Nimble will abort the program.

@see AssertionHandler

# NimbleAssertionHandler

Global backing interface for assertions that Nimble creates.
Defaults to a private test handler that passes through to XCTest.

``` swift
var NimbleAssertionHandler: AssertionHandler
```

If XCTest is not available, you must assign your own assertion handler
before using any matchers, otherwise Nimble will abort the program.

@see AssertionHandler
