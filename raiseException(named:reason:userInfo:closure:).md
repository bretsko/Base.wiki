# raiseException(named:reason:userInfo:closure:)

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

A Nimble matcher that succeeds when the actual expression raises an
exception with the specified name, reason, and/or&#19; userInfo.

``` swift
public func raiseException(named: String? = nil, reason: String? = nil, userInfo: NSDictionary? = nil, closure: ((NSException) -> Void)? = nil) -> Predicate<Any>
```

Alternatively, you can pass a closure to do any arbitrary custom matching
to the raised exception. The closure only gets called when an exception
is raised.

nil arguments indicates that the matcher should not attempt to match against
that parameter.

</dd>
</dl>

# raiseException(named:reason:userInfo:closure:)

<dl>
<dt><code>canImport(Darwin) && !SWIFT_PACKAGE</code></dt>
<dd>

A Nimble matcher that succeeds when the actual expression raises an
exception with the specified name, reason, and/or&#19; userInfo.

``` swift
public func raiseException(named: String? = nil, reason: String? = nil, userInfo: NSDictionary? = nil, closure: ((NSException) -> Void)? = nil) -> Predicate<Any>
```

Alternatively, you can pass a closure to do any arbitrary custom matching
to the raised exception. The closure only gets called when an exception
is raised.

nil arguments indicates that the matcher should not attempt to match against
that parameter.

</dd>
</dl>
