# ExampleGroup

Example groups are logical groupings of examples, defined with
the `describe` and `context` functions. Example groups can share
setup and teardown code.

``` swift
final public class ExampleGroup: NSObject
```

## Inheritance

`NSObject`

## Properties

### `description`

``` swift
var description: String
```

### `examples`

<dl>
<dt><code>canImport(Darwin)</code></dt>
<dd>

``` swift
var examples: [Example]
```

</dd>
</dl>

### `examples`

<dl>
<dt><code>!((canImport(Darwin)))</code></dt>
<dd>

``` swift
var examples: [Example]
```

</dd>
</dl>
