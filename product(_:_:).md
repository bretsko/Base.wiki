# product(\_:\_:)

Creates a sequence of each pair of elements of two underlying sequences.

``` swift
public func product<Base1: Sequence, Base2: Collection>(_ s1: Base1, _ s2: Base2) -> Product2<Base1, Base2>
```

Use this function to iterate over every pair of elements in two different
collections. The returned sequence yields 2-element tuples, where the first
element of the tuple is from the first collection and the second element is
from the second collection.

``` 
let numbers = 1...3
let colors = ["cerise", "puce", "heliotrope"]
for (number, color) in product(numbers, colors) {
    print("\(number): \(color)")
}
// 1: cerise
// 1: puce
// 1: heliotrope
// 2: cerise
// 2: puce
// 2: heliotrope
// 3: cerise
// 3: puce
// 3: heliotrope
```

The order of tuples in the returned sequence is consistent. The first
element of the first collection is paired with each element of the second
collection, then the second element of the first collection is paired with
each element of the second collection, and so on.

> 

## Parameters

  - s1: The first sequence to iterate over.
  - s2: The second sequence to iterate over.
