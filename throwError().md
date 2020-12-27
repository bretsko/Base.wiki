# throwError()

A Nimble matcher that succeeds when the actual expression throws an
error of the specified type or from the specified case.

``` swift
public func throwError() -> Predicate<Any>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparison by \_domain and \_code.

Alternatively, you can pass a closure to do any arbitrary custom matching
to the thrown error. The closure only gets called when an error was thrown.

nil arguments indicates that the matcher should not attempt to match against
that parameter.

# throwError()

A Nimble matcher that succeeds when the actual expression throws an
error of the specified type or from the specified case.

``` swift
public func throwError<Out>() -> Predicate<Out>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparison by \_domain and \_code.

Alternatively, you can pass a closure to do any arbitrary custom matching
to the thrown error. The closure only gets called when an error was thrown.

nil arguments indicates that the matcher should not attempt to match against
that parameter.
