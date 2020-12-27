# elementsEqual(\_:by:)

A Nimble matcher that succeeds when the actual sequence and the exepected sequence contain equivalent elements in
the same order, using the given predicate as the equivalence test.

``` swift
public func elementsEqual<Seq1: Sequence, Seq2: Sequence>(_ expectedValue: Seq2?, by areEquivalent: @escaping (Seq1.Element, Seq2.Element) -> Bool) -> Predicate<Seq1>
```

This is a matcher abstraction for https://developer.apple.com/documentation/swift/sequence/2949668-elementsequal
