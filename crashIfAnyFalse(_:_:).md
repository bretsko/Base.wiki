# crashIfAnyFalse(\_:\_:)

works like guard \!
checks if conditionSatisfied, crashes if not true

``` swift
public func crashIfAnyFalse(_ condsSatisfied: [Bool], _ message: Str? = nil)
```

# crashIfAnyFalse(\_:\_:)

works like guard \!
checks if conditionsSatisfied, crashes if not true

``` swift
public func crashIfAnyFalse(_ condsSatisfied: [() -> Bool], _ message: Str? = nil)
```
