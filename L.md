# L

``` swift
public struct L
```

## Properties

### `enabled`

logger state.

``` swift
var enabled = true
```

### `logLevel`

``` swift
var logLevel: LogLevel = .trace
```

### `useTerminalColors`

``` swift
var useTerminalColors = true
```

### `logToFile`

``` swift
var logToFile = false
```

### `logDestination`

``` swift
var logDestination: URL?
```

### `printHeading`

heading is the first word describing message for \[Error\] for error level, used by default because alhough in terminal colors are seen, Xcode terminal doesn't show them

``` swift
var printHeading: Bool = true
```

## Methods

### `trace(_:funcName:fileName:lineNumber:)`

``` swift
static func trace(_ message: Str, funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line)
```

### `debug(_:funcName:fileName:lineNumber:)`

``` swift
static func debug(_ message: Str, funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line)
```

### `info(_:funcName:fileName:lineNumber:)`

``` swift
static func info(_ message: Str, funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line)
```

### `warning(_:funcName:fileName:lineNumber:)`

``` swift
static func warning(_ message: Str, funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line)
```

### `error(_:funcName:fileName:lineNumber:)`

``` swift
static func error(_ message: Str, funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line)
```

### `crash(_:funcName:fileName:lineNumber:)`

``` swift
static func crash(_ message: Str, funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line) -> Never
```

### `log(_:funcName:fileName:lineNumber:)`

``` swift
private static func log(_ object: Str, funcName: Str, fileName: Str, lineNumber: Int)
```

### `crash(_:funcName:fileName:lineNumber:)`

``` swift
static func crash(_ error: LogError, funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line) -> Never
```

### `fetchFailed(funcName:fileName:lineNumber:)`

``` swift
static func fetchFailed(funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line) -> Never
```

### `notImpl(funcName:fileName:lineNumber:)`

``` swift
static func notImpl(funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line) -> Never
```

### `unhandled(funcName:fileName:lineNumber:)`

``` swift
static func unhandled(funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line) -> Never
```

### `childObligation(funcName:fileName:lineNumber:)`

``` swift
static func childObligation(funcName: Str = #function, fileName: Str = #file, lineNumber: Int = #line) -> Never
```
