# NMBExpectation

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
public class NMBExpectation: NSObject
```

</dd>
</dl>

## Inheritance

`NSObject`, `NSObject`

## Initializers

### `init(actualBlock:negative:file:line:)`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public init(actualBlock: @escaping () -> NSObject?, negative: Bool, file: FileString, line: UInt)
```

</dd>
</dl>

### `init(actualBlock:negative:file:line:)`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public init(actualBlock: @escaping () -> NSObject?, negative: Bool, file: FileString, line: UInt)
```

</dd>
</dl>

## Properties

### `withTimeout`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var withTimeout: (TimeInterval) -> NMBExpectation
```

</dd>
</dl>

### `to`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var to: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `toNot`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toNot: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toNotWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toNotWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `notTo`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var notTo: (NMBMatcher) -> Void
```

</dd>
</dl>

### `notToWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var notToWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `toEventually`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toEventually: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toEventuallyWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toEventuallyWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `toEventuallyNot`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toEventuallyNot: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toEventuallyNotWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toEventuallyNotWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `toNotEventually`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toNotEventually: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toNotEventuallyWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toNotEventuallyWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `withTimeout`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var withTimeout: (TimeInterval) -> NMBExpectation
```

</dd>
</dl>

### `to`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var to: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `toNot`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toNot: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toNotWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toNotWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `notTo`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var notTo: (NMBMatcher) -> Void
```

</dd>
</dl>

### `notToWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var notToWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `toEventually`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toEventually: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toEventuallyWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toEventuallyWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `toEventuallyNot`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toEventuallyNot: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toEventuallyNotWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toEventuallyNotWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

### `toNotEventually`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toNotEventually: (NMBMatcher) -> Void
```

</dd>
</dl>

### `toNotEventuallyWithDescription`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var toNotEventuallyWithDescription: (NMBMatcher, String) -> Void
```

</dd>
</dl>

## Methods

### `failWithMessage(_:file:line:)`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public class func failWithMessage(_ message: String, file: FileString, line: UInt)
```

</dd>
</dl>

### `failWithMessage(_:file:line:)`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public class func failWithMessage(_ message: String, file: FileString, line: UInt)
```

</dd>
</dl>
