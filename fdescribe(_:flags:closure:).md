# fdescribe(\_:flags:closure:)

Use this to quickly focus a `describe` closure, focusing the examples in the closure.
If any examples in the test suite are focused, only those examples are executed.
This trumps any explicitly focused or unfocused examples within the closure--they are all treated as focused.

``` swift
public func fdescribe(_ description: String, flags: FilterFlags = [:], closure: () -> Void)
```
