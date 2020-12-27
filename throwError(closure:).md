# throwError(closure:)

A Nimble matcher that succeeds when the actual expression throws any
error or when the passed closures' arbitrary custom matching succeeds.

``` swift
public func throwError(closure: @escaping ((Error) -> Void)) -> Predicate<Any>
```

This duplication to it's generic adequate is required to allow to receive
values of the existential type `Error` in the closure.

The closure only gets called when an error was thrown.

# throwError(closure:)

A Nimble matcher that succeeds when the actual expression throws any
error or when the passed closures' arbitrary custom matching succeeds.

``` swift
public func throwError<T: Error>(closure: @escaping ((T) -> Void)) -> Predicate<Any>
```

This duplication to it's generic adequate is required to allow to receive
values of the existential type `Error` in the closure.

The closure only gets called when an error was thrown.

# throwError(closure:)

A Nimble matcher that succeeds when the actual expression throws any
error or when the passed closures' arbitrary custom matching succeeds.

``` swift
public func throwError<Out>(closure: @escaping ((Error) -> Void)) -> Predicate<Out>
```

This duplication to it's generic adequate is required to allow to receive
values of the existential type `Error` in the closure.

The closure only gets called when an error was thrown.

# throwError(closure:)

A Nimble matcher that succeeds when the actual expression throws any
error or when the passed closures' arbitrary custom matching succeeds.

``` swift
public func throwError<T: Error, Out>(closure: @escaping ((T) -> Void)) -> Predicate<Out>
```

This duplication to it's generic adequate is required to allow to receive
values of the existential type `Error` in the closure.

The closure only gets called when an error was thrown.
