# endWith(\_:)

A Nimble matcher that succeeds when the actual sequence's last element
is equal to the expected value.

``` swift
public func endWith<S: Sequence, T: Equatable>(_ endingElement: T) -> Predicate<S> where S.Iterator.Element == T
```

# endWith(\_:)

A Nimble matcher that succeeds when the actual collection's last element
is equal to the expected object.

``` swift
public func endWith(_ endingElement: Any) -> Predicate<NMBOrderedCollection>
```

# endWith(\_:)

A Nimble matcher that succeeds when the actual string contains the expected substring
where the expected substring's location is the actual string's length minus the
expected substring's length.

``` swift
public func endWith(_ endingSubstring: String) -> Predicate<String>
```

# endWith(\_:)

A Nimble matcher that succeeds when the actual sequence's last element
is equal to the expected value.

``` swift
public func endWith<S: Sequence, T: Equatable>(_ endingElement: T) -> Predicate<S> where S.Iterator.Element == T
```

# endWith(\_:)

A Nimble matcher that succeeds when the actual collection's last element
is equal to the expected object.

``` swift
public func endWith(_ endingElement: Any) -> Predicate<NMBOrderedCollection>
```

# endWith(\_:)

A Nimble matcher that succeeds when the actual string contains the expected substring
where the expected substring's location is the actual string's length minus the
expected substring's length.

``` swift
public func endWith(_ endingSubstring: String) -> Predicate<String>
```
