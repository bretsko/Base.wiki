# Filter

A namespace for filter flag keys, defined primarily to make the
keys available in Objective-C.

``` swift
final public class Filter: _FilterBase
```

## Inheritance

[`_FilterBase`](/_FilterBase), [`_FilterBase`](/_FilterBase)

## Properties

### `focused`

Example and example groups with \[Focused:​ true\] are included in test runs,
excluding all other examples without this flag. Use this to only run one or
two tests that you're currently focusing on.

``` swift
var focused: String
```

### `pending`

Example and example groups with \[Pending:​ true\] are excluded from test runs.
Use this to temporarily suspend examples that you know do not pass yet.

``` swift
var pending: String
```
