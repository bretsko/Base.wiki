# crashIfAnyNotExpected(\_:expected:crashMessage:)

works like guard \!
checks if all cnditions are equal to expected value, crashes if not

``` swift
public func crashIfAnyNotExpected(_ conds: () -> Bool, expected: Bool = true, crashMessage: Str? = nil)
```
