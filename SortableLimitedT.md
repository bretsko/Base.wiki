# SortableLimitedT

Obj with many limits has many start / end states, which serve as boundaries
for ex for Int - Int.min, Int.max
MStep can move in 2 directions, and can count distance (between states), compare mstepSets\!
Obj with limits has one or many start / end states, which serve as boundaries
for ex for Int - Int.min, Int.max
MStep can move in 2 directions, and can count distance (between states), compare mstepSets\!

``` swift
public protocol SortableLimitedT: LimitedT, SortableP
```

## Inheritance

[`LimitedT`](/LimitedT), [`SortableP`](/SortableP)
