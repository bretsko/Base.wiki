# Behavior

A `Behavior` encapsulates a set of examples that can be re-used in several locations using the `itBehavesLike` function with a context instance of the generic type.

``` swift
open class Behavior<Context>
```

## Properties

### `name`

Override this variable if you want to provide custom name for this example group.

``` swift
var name: String
```

## Methods

### `spec(_:)`

Override this method in your behavior to define a set of reusable examples.

``` swift
open class func spec(_ aContext: @escaping () -> Context)
```

This behaves just like an example group defines using `describe` or `context`--it may contain any number of `beforeEach`
and `afterEach` closures, as well as any number of examples (defined using `it`).

#### Parameters

  - aContext: A closure that, when evaluated, returns a `Context` instance that provide the information on the subject.
