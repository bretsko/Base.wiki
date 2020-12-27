# chain(\_:\_:)

Returns a new sequence that iterates over the two given sequences, one
followed by the other.

``` swift
public func chain<S1, S2>(_ s1: S1, _ s2: S2) -> Chain2<S1, S2>
```

You can pass any two sequences or collections that have the same element
type as this sequence. This example chains a closed range of `Int` with an
array of `Int`:

``` 
let small = 1...3
let big = [100, 200, 300]
for num in chain(small, big) {
    print(num)
}
// 1
// 2
// 3
// 100
// 200
// 300
```

> 

## Parameters

  - s1: The first sequence.
  - s2: The second sequence.

## Returns

A sequence that iterates first over the elements of `s1`, and then over the elements of `s2`.
