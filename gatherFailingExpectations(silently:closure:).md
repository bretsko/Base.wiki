# gatherFailingExpectations(silently:closure:)

Captures failed expectations that occur in the given closure. Note that all
expectations will still go through to the default Nimble handler.

``` swift
public func gatherFailingExpectations(silently: Bool = false, closure: () -> Void) -> [AssertionRecord]
```

This can be useful if you want to gather information about failed
expectations that occur within a closure.

@param silently expectations are no longer send to the default Nimble
assertion handler when this is true. Defaults to false.

@see gatherExpectations
@see raiseException source for an example use case.

# gatherFailingExpectations(silently:closure:)

Captures failed expectations that occur in the given closure. Note that all
expectations will still go through to the default Nimble handler.

``` swift
public func gatherFailingExpectations(silently: Bool = false, closure: () -> Void) -> [AssertionRecord]
```

This can be useful if you want to gather information about failed
expectations that occur within a closure.

@param silently expectations are no longer send to the default Nimble
assertion handler when this is true. Defaults to false.

@see gatherExpectations
@see raiseException source for an example use case.
