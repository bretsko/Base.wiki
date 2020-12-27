# describe(\_:flags:closure:)

Defines an example group. Example groups are logical groupings of examples.
Example groups can share setup and teardown code.

``` swift
public func describe(_ description: String, flags: FilterFlags = [:], closure: () -> Void)
```

## Parameters

  - description: An arbitrary string describing the example group.
  - closure: A closure that can contain other examples.
  - flags: A mapping of string keys to booleans that can be used to filter examples or example groups.
