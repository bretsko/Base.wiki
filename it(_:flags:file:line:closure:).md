# it(\_:flags:file:line:closure:)

Defines an example. Examples use assertions to demonstrate how code should
behave. These are like "tests" in XCTest.

``` swift
public func it(_ description: String, flags: FilterFlags = [:], file: FileString = #file, line: UInt = #line, closure: @escaping () -> Void)
```

## Parameters

  - description: An arbitrary string describing what the example is meant to specify.
  - closure: A closure that can contain assertions.
  - flags: A mapping of string keys to booleans that can be used to filter examples or example groups. Empty by default.
  - file: The absolute path to the file containing the example. A sensible default is provided.
  - line: The line containing the example. A sensible default is provided.
