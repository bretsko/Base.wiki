# xdescribe(\_:flags:closure:)

Use this to quickly mark a `describe` closure as pending.
This disables all examples within the closure.

``` swift
public func xdescribe(_ description: String, flags: FilterFlags, closure: () -> Void)
```
