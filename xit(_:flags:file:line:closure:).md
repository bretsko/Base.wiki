# xit(\_:flags:file:line:closure:)

Use this to quickly mark an `it` closure as pending.
This disables the example and ensures the code within the closure is never run.

``` swift
public func xit(_ description: String, flags: FilterFlags = [:], file: FileString = #file, line: UInt = #line, closure: @escaping () -> Void)
```
