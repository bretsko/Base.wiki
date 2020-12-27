# Expectation

``` swift
public struct Expectation<T>
```

## Initializers

### `init(expression:)`

``` swift
public init(expression: Expression<T>)
```

### `init(expression:)`

``` swift
public init(expression: Expression<T>)
```

## Properties

### `expression`

``` swift
let expression: Expression<T>
```

### `expression`

``` swift
let expression: Expression<T>
```

## Methods

### `verify(_:_:)`

``` swift
public func verify(_ pass: Bool, _ message: FailureMessage)
```

### `to(_:description:)`

/////////////// OLD API /////////////////////
DEPRECATED:​ Tests the actual value using a matcher to match.

``` swift
public func to<U>(_ matcher: U, description: String? = nil) where U: Matcher, U.ValueType == T
```

### `toNot(_:description:)`

DEPRECATED:​ Tests the actual value using a matcher to not match.

``` swift
public func toNot<U>(_ matcher: U, description: String? = nil) where U: Matcher, U.ValueType == T
```

### `notTo(_:description:)`

DEPRECATED:​ Tests the actual value using a matcher to not match.

``` swift
public func notTo<U>(_ matcher: U, description: String? = nil) where U: Matcher, U.ValueType == T
```

Alias to toNot().

### `to(_:description:)`

/////////////// NEW API /////////////////////
Tests the actual value using a matcher to match.

``` swift
public func to(_ predicate: Predicate<T>, description: String? = nil)
```

### `toNot(_:description:)`

Tests the actual value using a matcher to not match.

``` swift
public func toNot(_ predicate: Predicate<T>, description: String? = nil)
```

### `notTo(_:description:)`

Tests the actual value using a matcher to not match.

``` swift
public func notTo(_ predicate: Predicate<T>, description: String? = nil)
```

Alias to toNot().

### `toEventually(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to match by checking continuously
at each pollInterval until the timeout is reached.

``` swift
public func toEventually(_ predicate: Predicate<T>, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil)
```

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toEventuallyNot(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to not match by checking
continuously at each pollInterval until the timeout is reached.

``` swift
public func toEventuallyNot(_ predicate: Predicate<T>, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil)
```

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toNotEventually(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to not match by checking
continuously at each pollInterval until the timeout is reached.

``` swift
public func toNotEventually(_ predicate: Predicate<T>, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil)
```

Alias of toEventuallyNot()

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toEventually(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to match by checking continuously
at each pollInterval until the timeout is reached.

``` swift
public func toEventually<U>(_ matcher: U, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil) where U: Matcher, U.ValueType == T
```

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toEventuallyNot(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to not match by checking
continuously at each pollInterval until the timeout is reached.

``` swift
public func toEventuallyNot<U>(_ matcher: U, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil) where U: Matcher, U.ValueType == T
```

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toNotEventually(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to not match by checking
continuously at each pollInterval until the timeout is reached.

``` swift
public func toNotEventually<U>(_ matcher: U, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil) where U: Matcher, U.ValueType == T
```

Alias of toEventuallyNot()

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `verify(_:_:)`

``` swift
public func verify(_ pass: Bool, _ message: FailureMessage)
```

### `to(_:description:)`

/////////////// OLD API /////////////////////
DEPRECATED:​ Tests the actual value using a matcher to match.

``` swift
public func to<U>(_ matcher: U, description: String? = nil) where U: Matcher, U.ValueType == T
```

### `toNot(_:description:)`

DEPRECATED:​ Tests the actual value using a matcher to not match.

``` swift
public func toNot<U>(_ matcher: U, description: String? = nil) where U: Matcher, U.ValueType == T
```

### `notTo(_:description:)`

DEPRECATED:​ Tests the actual value using a matcher to not match.

``` swift
public func notTo<U>(_ matcher: U, description: String? = nil) where U: Matcher, U.ValueType == T
```

Alias to toNot().

### `to(_:description:)`

/////////////// NEW API /////////////////////
Tests the actual value using a matcher to match.

``` swift
public func to(_ predicate: Predicate<T>, description: String? = nil)
```

### `toNot(_:description:)`

Tests the actual value using a matcher to not match.

``` swift
public func toNot(_ predicate: Predicate<T>, description: String? = nil)
```

### `notTo(_:description:)`

Tests the actual value using a matcher to not match.

``` swift
public func notTo(_ predicate: Predicate<T>, description: String? = nil)
```

Alias to toNot().

### `toEventually(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to match by checking continuously
at each pollInterval until the timeout is reached.

``` swift
public func toEventually(_ predicate: Predicate<T>, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil)
```

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toEventuallyNot(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to not match by checking
continuously at each pollInterval until the timeout is reached.

``` swift
public func toEventuallyNot(_ predicate: Predicate<T>, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil)
```

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toNotEventually(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to not match by checking
continuously at each pollInterval until the timeout is reached.

``` swift
public func toNotEventually(_ predicate: Predicate<T>, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil)
```

Alias of toEventuallyNot()

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toEventually(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to match by checking continuously
at each pollInterval until the timeout is reached.

``` swift
public func toEventually<U>(_ matcher: U, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil) where U: Matcher, U.ValueType == T
```

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toEventuallyNot(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to not match by checking
continuously at each pollInterval until the timeout is reached.

``` swift
public func toEventuallyNot<U>(_ matcher: U, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil) where U: Matcher, U.ValueType == T
```

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.

### `toNotEventually(_:timeout:pollInterval:description:)`

Tests the actual value using a matcher to not match by checking
continuously at each pollInterval until the timeout is reached.

``` swift
public func toNotEventually<U>(_ matcher: U, timeout: TimeInterval = AsyncDefaults.Timeout, pollInterval: TimeInterval = AsyncDefaults.PollInterval, description: String? = nil) where U: Matcher, U.ValueType == T
```

Alias of toEventuallyNot()

@discussion
This function manages the main run loop (`NSRunLoop.mainRunLoop()`) while this function
is executing. Any attempts to touch the run loop may cause non-deterministic behavior.
