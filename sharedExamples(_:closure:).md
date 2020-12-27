# sharedExamples(\_:closure:)

Defines a group of shared examples. These examples can be re-used in several locations
by using the `itBehavesLike` function.

``` swift
public func sharedExamples(_ name: String, closure: @escaping () -> Void)
```

## Parameters

  - name: The name of the shared example group. This must be unique across all shared example groups defined in a test suite.
  - closure: A closure containing the examples. This behaves just like an example group defined using `describe` or `context`--the closure may contain any number of `beforeEach` and `afterEach` closures, as well as any number of examples (defined using `it`).

# sharedExamples(\_:closure:)

Defines a group of shared examples. These examples can be re-used in several locations
by using the `itBehavesLike` function.

``` swift
public func sharedExamples(_ name: String, closure: @escaping SharedExampleClosure)
```

## Parameters

  - name: The name of the shared example group. This must be unique across all shared example groups defined in a test suite.
  - closure: \`\`\`
    The closure takes a SharedExampleContext as an argument. This context is a function
    that can be executed to retrieve parameters passed in via an `itBehavesLike` function.
    ``` 
    ```
