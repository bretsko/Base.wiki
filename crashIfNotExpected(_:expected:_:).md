# crashIfNotExpected(\_:expected:\_:)

works like guard \!
checks if conditionSatisfied, crashes if not true

``` swift
public func crashIfNotExpected(_ cond: () -> Bool, expected: Bool = true, _ message: Str? = nil)
```
