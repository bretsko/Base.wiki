# allPass(\_:)

``` swift
public func allPass<T, U>(_ passFunc: @escaping (T?) throws -> Bool) -> Predicate<U> where U: Sequence, T == U.Iterator.Element
```

# allPass(\_:)

``` swift
public func allPass<S, M>(_ elementMatcher: M) -> Predicate<S> where S: Sequence, M: Matcher, S.Iterator.Element == M.ValueType
```

# allPass(\_:)

``` swift
public func allPass<S>(_ elementPredicate: Predicate<S.Iterator.Element>) -> Predicate<S> where S: Sequence
```

# allPass(\_:)

``` swift
public func allPass<T, U>(_ passFunc: @escaping (T?) throws -> Bool) -> Predicate<U> where U: Sequence, T == U.Iterator.Element
```

# allPass(\_:)

``` swift
public func allPass<S, M>(_ elementMatcher: M) -> Predicate<S> where S: Sequence, M: Matcher, S.Iterator.Element == M.ValueType
```

# allPass(\_:)

``` swift
public func allPass<S>(_ elementPredicate: Predicate<S.Iterator.Element>) -> Predicate<S> where S: Sequence
```
