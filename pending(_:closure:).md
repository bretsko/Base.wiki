# pending(\_:closure:)

Defines an example or example group that should not be executed. Use `pending` to temporarily disable
examples or groups that should not be run yet.

``` swift
public func pending(_ description: String, closure: () -> Void)
```

## Parameters

  - description: An arbitrary string describing the example or example group.
  - closure: A closure that will not be evaluated.
