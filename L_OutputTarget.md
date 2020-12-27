# L.OutputTarget

Output target of L.Rainbow.

``` swift
enum OutputTarget
```

  - Unknown: Unknown target.

  - Console: A valid console is detected connected.

  - XcodeColors: Used in Xcode with XcodeColors enabled.

## Enumeration Cases

### `unknown`

``` swift
case unknown
```

### `console`

``` swift
case console
```

### `xcodeColors`

``` swift
case xcodeColors
```

## Properties

### `current`

Detected output target by current envrionment.

``` swift
var current: OutputTarget
```
