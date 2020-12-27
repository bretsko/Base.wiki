# elementsEqual(\_:)

A Nimble matcher that succeeds when the actual sequence contain the same elements in the same order to the exepected sequence.

``` swift
public func elementsEqual<S: Sequence>(_ expectedValue: S?) -> Predicate<S> where S.Element: Equatable
```

# elementsEqual(\_:)

A Nimble matcher that succeeds when the actual sequence and the exepected sequence contain the same elements in
the same order.

``` swift
public func elementsEqual<Seq1: Sequence, Seq2: Sequence>(_ expectedValue: Seq2?) -> Predicate<Seq1> where Seq1.Element: Equatable, Seq1.Element == Seq2.Element
```

This is a matcher abstraction for https://developer.apple.com/documentation/swift/sequence/2854213-elementsequal
