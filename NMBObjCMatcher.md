# NMBObjCMatcher

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public class NMBObjCMatcher: NSObject, NMBMatcher
```

</dd>
</dl>

## Inheritance

[`NMBMatcher`](/NMBMatcher), [`NMBMatcher`](/NMBMatcher), [`NMBMatcher`](/NMBMatcher), [`NMBMatcher`](/NMBMatcher), `NSObject`, `NSObject`

## Initializers

### `init(canMatchNil:matcher:notMatcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public init(canMatchNil: Bool, matcher: @escaping MatcherBlock, notMatcher: @escaping MatcherBlock)
```

</dd>
</dl>

### `init(matcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public convenience init(matcher: @escaping MatcherBlock)
```

</dd>
</dl>

### `init(canMatchNil:matcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public convenience init(canMatchNil: Bool, matcher: @escaping MatcherBlock)
```

</dd>
</dl>

### `init(matcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public convenience init(matcher: @escaping FullMatcherBlock)
```

</dd>
</dl>

### `init(canMatchNil:matcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public convenience init(canMatchNil: Bool, matcher: @escaping FullMatcherBlock)
```

</dd>
</dl>

### `init(canMatchNil:matcher:notMatcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public init(canMatchNil: Bool, matcher: @escaping MatcherBlock, notMatcher: @escaping MatcherBlock)
```

</dd>
</dl>

### `init(matcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public convenience init(matcher: @escaping MatcherBlock)
```

</dd>
</dl>

### `init(canMatchNil:matcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public convenience init(canMatchNil: Bool, matcher: @escaping MatcherBlock)
```

</dd>
</dl>

### `init(matcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public convenience init(matcher: @escaping FullMatcherBlock)
```

</dd>
</dl>

### `init(canMatchNil:matcher:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public convenience init(canMatchNil: Bool, matcher: @escaping FullMatcherBlock)
```

</dd>
</dl>

## Methods

### `matches(_:failureMessage:location:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public func matches(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### `doesNotMatch(_:failureMessage:location:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public func doesNotMatch(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### `allPassMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func allPassMatcher(_ matcher: NMBMatcher) -> NMBPredicate
```

</dd>
</dl>

### `beAKindOfMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beAKindOfMatcher(_ expected: AnyClass) -> NMBMatcher
```

</dd>
</dl>

### `beAnInstanceOfMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beAnInstanceOfMatcher(_ expected: AnyClass) -> NMBMatcher
```

</dd>
</dl>

### `beCloseToMatcher(_:within:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beCloseToMatcher(_ expected: NSNumber, within: CDouble) -> NMBObjCBeCloseToMatcher
```

</dd>
</dl>

### `beEmptyMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beEmptyMatcher() -> NMBPredicate
```

</dd>
</dl>

### `beGreaterThanMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beGreaterThanMatcher(_ expected: NMBComparable?) -> NMBMatcher
```

</dd>
</dl>

### `beGreaterThanOrEqualToMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beGreaterThanOrEqualToMatcher(_ expected: NMBComparable?) -> NMBMatcher
```

</dd>
</dl>

### `beIdenticalToMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beIdenticalToMatcher(_ expected: NSObject?) -> NMBMatcher
```

</dd>
</dl>

### `beLessThanMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beLessThanMatcher(_ expected: NMBComparable?) -> NMBMatcher
```

</dd>
</dl>

### `beLessThanOrEqualToMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beLessThanOrEqualToMatcher(_ expected: NMBComparable?) -> NMBMatcher
```

</dd>
</dl>

### `beTruthyMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beTruthyMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beFalsyMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beFalsyMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beTrueMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beTrueMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beFalseMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beFalseMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beNilMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beNilMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beginWithMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beginWithMatcher(_ expected: Any) -> NMBMatcher
```

</dd>
</dl>

### `containMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func containMatcher(_ expected: [NSObject]) -> NMBMatcher
```

</dd>
</dl>

### `containElementSatisfyingMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func containElementSatisfyingMatcher(_ predicate: @escaping ((NSObject) -> Bool)) -> NMBMatcher
```

</dd>
</dl>

### `endWithMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func endWithMatcher(_ expected: Any) -> NMBMatcher
```

</dd>
</dl>

### `equalMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func equalMatcher(_ expected: NSObject) -> NMBMatcher
```

</dd>
</dl>

### `haveCountMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func haveCountMatcher(_ expected: NSNumber) -> NMBMatcher
```

</dd>
</dl>

### `matchMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func matchMatcher(_ expected: NSString) -> NMBMatcher
```

</dd>
</dl>

### `raiseExceptionMatcher()`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public class func raiseExceptionMatcher() -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `satisfyAllOfMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func satisfyAllOfMatcher(_ matchers: [NMBMatcher]) -> NMBPredicate
```

</dd>
</dl>

### `satisfyAnyOfMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func satisfyAnyOfMatcher(_ matchers: [NMBMatcher]) -> NMBPredicate
```

</dd>
</dl>

### `matches(_:failureMessage:location:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public func matches(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### `doesNotMatch(_:failureMessage:location:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
public func doesNotMatch(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### `allPassMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func allPassMatcher(_ matcher: NMBMatcher) -> NMBPredicate
```

</dd>
</dl>

### `beAKindOfMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beAKindOfMatcher(_ expected: AnyClass) -> NMBMatcher
```

</dd>
</dl>

### `beAnInstanceOfMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beAnInstanceOfMatcher(_ expected: AnyClass) -> NMBMatcher
```

</dd>
</dl>

### `beCloseToMatcher(_:within:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beCloseToMatcher(_ expected: NSNumber, within: CDouble) -> NMBObjCBeCloseToMatcher
```

</dd>
</dl>

### `beEmptyMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beEmptyMatcher() -> NMBPredicate
```

</dd>
</dl>

### `beGreaterThanMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beGreaterThanMatcher(_ expected: NMBComparable?) -> NMBMatcher
```

</dd>
</dl>

### `beGreaterThanOrEqualToMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beGreaterThanOrEqualToMatcher(_ expected: NMBComparable?) -> NMBMatcher
```

</dd>
</dl>

### `beIdenticalToMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beIdenticalToMatcher(_ expected: NSObject?) -> NMBMatcher
```

</dd>
</dl>

### `beLessThanMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beLessThanMatcher(_ expected: NMBComparable?) -> NMBMatcher
```

</dd>
</dl>

### `beLessThanOrEqualToMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beLessThanOrEqualToMatcher(_ expected: NMBComparable?) -> NMBMatcher
```

</dd>
</dl>

### `beTruthyMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beTruthyMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beFalsyMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beFalsyMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beTrueMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beTrueMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beFalseMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beFalseMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beNilMatcher()`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beNilMatcher() -> NMBMatcher
```

</dd>
</dl>

### `beginWithMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func beginWithMatcher(_ expected: Any) -> NMBMatcher
```

</dd>
</dl>

### `containMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func containMatcher(_ expected: [NSObject]) -> NMBMatcher
```

</dd>
</dl>

### `containElementSatisfyingMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func containElementSatisfyingMatcher(_ predicate: @escaping ((NSObject) -> Bool)) -> NMBMatcher
```

</dd>
</dl>

### `endWithMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func endWithMatcher(_ expected: Any) -> NMBMatcher
```

</dd>
</dl>

### `equalMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func equalMatcher(_ expected: NSObject) -> NMBMatcher
```

</dd>
</dl>

### `haveCountMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func haveCountMatcher(_ expected: NSNumber) -> NMBMatcher
```

</dd>
</dl>

### `matchMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func matchMatcher(_ expected: NSString) -> NMBMatcher
```

</dd>
</dl>

### `raiseExceptionMatcher()`

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

``` swift
@objc public class func raiseExceptionMatcher() -> NMBObjCRaiseExceptionMatcher
```

</dd>
</dl>

### `satisfyAllOfMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func satisfyAllOfMatcher(_ matchers: [NMBMatcher]) -> NMBPredicate
```

</dd>
</dl>

### `satisfyAnyOfMatcher(_:)`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
@objc public class func satisfyAnyOfMatcher(_ matchers: [NMBMatcher]) -> NMBPredicate
```

</dd>
</dl>
