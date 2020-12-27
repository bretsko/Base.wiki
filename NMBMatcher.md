# NMBMatcher

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

Objective-C interface to the Swift variant of Matcher.

``` swift
@objc public protocol NMBMatcher
```

</dd>
</dl>

## Requirements

### matches(\_:​failureMessage:​location:​)

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
func matches(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### doesNotMatch(\_:​failureMessage:​location:​)

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
func doesNotMatch(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### matches(\_:​failureMessage:​location:​)

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
func matches(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>

### doesNotMatch(\_:​failureMessage:​location:​)

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
func doesNotMatch(_ actualBlock: @escaping () -> NSObject?, failureMessage: FailureMessage, location: SourceLocation) -> Bool
```

</dd>
</dl>
