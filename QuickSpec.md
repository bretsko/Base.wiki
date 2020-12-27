# QuickSpec

<dl>
<dt><code>SWIFT_PACKAGE</code></dt>
<dd>

``` swift
open class QuickSpec: QuickSpecBase
```

</dd>
</dl>

## Inheritance

`QuickSpecBase`

## Initializers

### `init()`

<dl>
<dt><code>SWIFT_PACKAGE, !canImport(Darwin)</code></dt>
<dd>

``` swift
public required init()
```

</dd>
</dl>

### `init(name:testClosure:)`

<dl>
<dt><code>SWIFT_PACKAGE, !canImport(Darwin)</code></dt>
<dd>

``` swift
public required init(name: String, testClosure: @escaping (XCTestCase) throws -> Swift.Void)
```

</dd>
</dl>

### `init()`

<dl>
<dt><code>SWIFT_PACKAGE, !((!canImport(Darwin)))</code></dt>
<dd>

``` swift
public required override init()
```

</dd>
</dl>

## Properties

### `current`

<dl>
<dt><code>SWIFT_PACKAGE</code></dt>
<dd>

Returns the currently executing spec. Use in specs that require XCTestCase
methods, e.g. expectation(description:​).

``` swift
var current: QuickSpec!
```

</dd>
</dl>

### `defaultTestSuite`

<dl>
<dt><code>SWIFT_PACKAGE, !((!canImport(Darwin)))</code></dt>
<dd>

This method is used as a hook for the following two purposes

``` swift
var defaultTestSuite: XCTestSuite
```

1.  Performing all configurations
2.  Gathering examples for each spec classes

On Linux, those are done in `LinuxMain.swift` and `Quick.QCKMain`. But
SwiftPM on macOS does not have the mechanism (test cases are automatically
discovered powered by Objective-C runtime), so we needed the alternative
way.

</dd>
</dl>

### `allTests`

<dl>
<dt><code>SWIFT_PACKAGE, !canImport(Darwin)</code></dt>
<dd>

``` swift
var allTests: [(String, (QuickSpec) -> () throws -> Void)]
```

</dd>
</dl>

## Methods

### `spec()`

<dl>
<dt><code>SWIFT_PACKAGE</code></dt>
<dd>

``` swift
open func spec()
```

</dd>
</dl>

### `_qck_testMethodSelectors()`

<dl>
<dt><code>SWIFT_PACKAGE, !((!canImport(Darwin)))</code></dt>
<dd>

``` swift
override open class func _qck_testMethodSelectors() -> [String]
```

</dd>
</dl>
