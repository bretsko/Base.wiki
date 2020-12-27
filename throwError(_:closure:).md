# throwError(\_:closure:)

A Nimble matcher that succeeds when the actual expression throws an
error of the specified type or from the specified case.

``` swift
public func throwError<T: Error>(_ error: T, closure: ((Error) -> Void)? = nil) -> Predicate<Any>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparision by \_domain and \_code.

Alternatively, you can pass a closure to do any arbitrary custom matching
to the thrown error. The closure only gets called when an error was thrown.

nil arguments indicates that the matcher should not attempt to match against
that parameter.

# throwError(\_:closure:)

A Nimble matcher that succeeds when the actual expression throws an
error of the specified type or from the specified case.

``` swift
public func throwError<T: Error & Equatable>(_ error: T, closure: ((T) -> Void)? = nil) -> Predicate<Any>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparision by \_domain and \_code.

Alternatively, you can pass a closure to do any arbitrary custom matching
to the thrown error. The closure only gets called when an error was thrown.

nil arguments indicates that the matcher should not attempt to match against
that parameter.

# throwError(\_:closure:)

A Nimble matcher that succeeds when the actual expression throws an
error of the specified type or from the specified case.

``` swift
public func throwError<T: Error, Out>(_ error: T, closure: ((Error) -> Void)? = nil) -> Predicate<Out>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparision by \_domain and \_code.

Alternatively, you can pass a closure to do any arbitrary custom matching
to the thrown error. The closure only gets called when an error was thrown.

nil arguments indicates that the matcher should not attempt to match against
that parameter.

# throwError(\_:closure:)

A Nimble matcher that succeeds when the actual expression throws an
error of the specified type or from the specified case.

``` swift
public func throwError<T: Error & Equatable, Out>(_ error: T, closure: ((T) -> Void)? = nil) -> Predicate<Out>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparision by \_domain and \_code.

Alternatively, you can pass a closure to do any arbitrary custom matching
to the thrown error. The closure only gets called when an error was thrown.

nil arguments indicates that the matcher should not attempt to match against
that parameter.
