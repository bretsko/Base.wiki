# Str.RandomStringType

``` swift
enum RandomStringType
```

## Enumeration Cases

### `alphanumeric`

The character set with 36 (`A-Z+0-9`, case insensitive) or 62 (`A-Z+a-z+0-9`, case-sensitive) alphanumeric chars.

``` swift
case alphanumeric(caseSensitive: Bool)
```

### `alphabetic`

The character set with 26 (`A-Z`, case insensitive) or 52 (`A-Z+a-z`, case-sensitive) Latin letters.

``` swift
case alphabetic(caseSensitive: Bool)
```

### `numeric`

The character set with 0-9

``` swift
case numeric
```

## Properties

### `charSet`

``` swift
var charSet: Str
```
