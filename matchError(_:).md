# matchError(\_:)

A Nimble matcher that succeeds when the actual expression evaluates to an
error from the specified case.

``` swift
public func matchError<T: Error>(_ error: T) -> Predicate<Error>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparison by \_domain and \_code.

# matchError(\_:)

A Nimble matcher that succeeds when the actual expression evaluates to an
error from the specified case.

``` swift
public func matchError<T: Error & Equatable>(_ error: T) -> Predicate<Error>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparision by \_domain and \_code.

# matchError(\_:)

A Nimble matcher that succeeds when the actual expression evaluates to an
error of the specified type

``` swift
public func matchError<T: Error>(_ errorType: T.Type) -> Predicate<Error>
```

# matchError(\_:)

A Nimble matcher that succeeds when the actual expression evaluates to an
error from the specified case.

``` swift
public func matchError<T: Error>(_ error: T) -> Predicate<Error>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparison by \_domain and \_code.

# matchError(\_:)

A Nimble matcher that succeeds when the actual expression evaluates to an
error from the specified case.

``` swift
public func matchError<T: Error & Equatable>(_ error: T) -> Predicate<Error>
```

Errors are tried to be compared by their implementation of Equatable,
otherwise they fallback to comparision by \_domain and \_code.

# matchError(\_:)

A Nimble matcher that succeeds when the actual expression evaluates to an
error of the specified type

``` swift
public func matchError<T: Error>(_ errorType: T.Type) -> Predicate<Error>
```
