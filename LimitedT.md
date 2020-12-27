# LimitedT

Obj with limits has one or many start / end states, which serve as boundaries
for ex for Int - Int.min, Int.max
MStep can move in 2 directions, and can count distance (between states), compare mstepSets\!

``` swift
public protocol LimitedT
```

## Requirements

### startState

``` swift
var startState: Self
```

### endState

``` swift
var endState: Self
```
