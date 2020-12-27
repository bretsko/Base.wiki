# waitUntil(timeout:file:line:action:)

Wait asynchronously until the done closure is called or the timeout has been reached.

``` swift
public func waitUntil(timeout: TimeInterval = AsyncDefaults.Timeout, file: FileString = #file, line: UInt = #line, action: @escaping (@escaping () -> Void) -> Void)
```

@discussion
Call the done() closure to indicate the waiting has completed.

This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

# waitUntil(timeout:file:line:action:)

Wait asynchronously until the done closure is called or the timeout has been reached.

``` swift
public func waitUntil(timeout: TimeInterval = AsyncDefaults.Timeout, file: FileString = #file, line: UInt = #line, action: @escaping (@escaping () -> Void) -> Void)
```

@discussion
Call the done() closure to indicate the waiting has completed.

This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.
