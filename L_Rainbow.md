# L.Rainbow

``` swift
struct Rainbow
```

## Properties

### `outputTarget`

Output target for `L.Rainbow`. `L.Rainbow` should detect correct target itself, so you rarely need to set it.
However, if you want the colorized string to be different, or the detection is not correct, you can set it manually.

``` swift
var outputTarget = OutputTarget.current
```

### `enabled`

Enable `L.Rainbow` to colorize string or not. Default is `true`.

``` swift
var enabled = true
```

## Methods

### `extractModes(for:)`

``` swift
public static func extractModes(for str: Str) -> (color: Color?, backgroundColor: BackgroundColor?,
            styles: [Style]?, text: Str)
```

### `generateString(forColor:backgroundColor:styles:_:)`

``` swift
static func generateString(forColor color: Color?, backgroundColor: BackgroundColor?, styles: [Style]?, _ text: Str) -> Str
```
