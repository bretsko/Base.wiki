# QuickTestSuite

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

A base class for a class cluster of Quick test suites, that should correctly
build dynamic test suites for XCTest to execute.

``` swift
public class QuickTestSuite: XCTestSuite
```

</dd>
</dl>

## Inheritance

`XCTestSuite`

## Methods

### `selectedTestSuite(forTestCaseWithName:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

Construct a test suite for a specific, selected subset of test cases (rather
than the default, which as all test cases).

``` swift
@objc public static func selectedTestSuite(forTestCaseWithName name: String) -> QuickTestSuite?
```

If this method is called multiple times for the same test case class, e.g..

FooSpec/testFoo
FooSpec/testBar

It is expected that the first call should return a valid test suite, and
all subsequent calls should return `nil`.

</dd>
</dl>
