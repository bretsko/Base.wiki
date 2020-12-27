# itBehavesLike(\_:flags:file:line:sharedExampleContext:)

Inserts the examples defined using a `sharedExamples` function into the current example group.
The shared examples are executed at this location, as if they were written out manually.
This function also passes those shared examples a context that can be evaluated to give the shared
examples extra information on the subject of the example.

``` swift
public func itBehavesLike(_ name: String, flags: FilterFlags = [:], file: FileString = #file, line: UInt = #line, sharedExampleContext: @escaping SharedExampleContext)
```

## Parameters

  - name: The name of the shared examples group to be executed. This must be identical to the name of a shared examples group defined using `sharedExamples`. If there are no shared examples that match the name given, an exception is thrown and the test suite will crash.
  - sharedExampleContext: A closure that, when evaluated, returns key-value pairs that provide the shared examples with extra information on the subject of the example.
  - flags: A mapping of string keys to booleans that can be used to filter examples or example groups. Empty by default.
  - file: The absolute path to the file containing the current example group. A sensible default is provided.
  - line: The line containing the current example group. A sensible default is provided.
