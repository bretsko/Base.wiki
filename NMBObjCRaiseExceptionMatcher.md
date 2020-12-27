# NMBObjCRaiseExceptionMatcher

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
public class NMBObjCRaiseExceptionMatcher: NSObject, NMBMatcher
```

</dd>
</dl>

## Inheritance

[`NMBMatcher`](/NMBMatcher), [`NMBMatcher`](/NMBMatcher), [`NMBMatcher`](/NMBMatcher), [`NMBMatcher`](/NMBMatcher), `NSObject`, `NSObject`

## Properties

### `named`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var named: (_ name: String) -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `reason`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var reason: (_ reason: String?) -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `userInfo`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var userInfo: (_ userInfo: NSDictionary?) -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `satisfyingBlock`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var satisfyingBlock: (_ block: ((NSException) -> Void)?) -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `named`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var named: (_ name: String) -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `reason`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var reason: (_ reason: String?) -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `userInfo`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var userInfo: (_ userInfo: NSDictionary?) -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `satisfyingBlock`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
var satisfyingBlock: (_ block: ((NSException) -> Void)?) -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

## Methods

### `matches(_:failureMessage:location:)`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public func matches(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### `doesNotMatch(_:failureMessage:location:)`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public func doesNotMatch(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### `matches(_:failureMessage:location:)`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public func matches(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### `doesNotMatch(_:failureMessage:location:)`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public func doesNotMatch(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>
