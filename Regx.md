# Regx

``` swift
public enum Regx
```

## Inheritance

`Hashable`

## Initializers

### `init(pattern:)`

``` swift
init(pattern: Str)
```

### `init(_:)`

``` swift
init(_ pattern: Pattern)
```

## Enumeration Cases

### `regex`

``` swift
case regex(: Pattern)
```

### `custom`

``` swift
case custom(: Str)
```

## Properties

### `pattern`

Regular expression pattern that will be used to evaluate a specific str.

``` swift
var pattern: Str
```

## Methods

### `match(_:with:)`

Evaluates a str for all instances of a regular expression pattern and returns a list of matched ranges for that str.

``` swift
func match(_ str: Str, with options: NSRegularExpression.Options = []) -> [Range<StrIdx>]
```

#### Parameters

  - str: The str that will be evaluated.
  - options: Regular expression options that are applied to the str during matching. Defaults to \[\].

#### Returns

A list of matches.

### `getMatches(for:with:)`

Evaluates a str for all instances of a regular expression pattern and returns a list of matched strings for that str.

``` swift
func getMatches(for str: Str, with options: NSRegularExpression.Options = []) -> [Str]
```

#### Parameters

  - str: The str that will be evaluated.
  - options: Regular expression options that are applied to the str during matching. Defaults to \[\].

#### Returns

A list of matches.

### `test(str:with:)`

Tests a str to see if it matches the regular expression pattern.

``` swift
func test(str: Str, with options: NSRegularExpression.Options = []) -> Bool
```

#### Parameters

  - str: The str that will be evaluated.
  - options: Regular expression options that are applied to the str during matching. Defaults to \[\].

#### Returns

`true` if str passes the test, otherwise, `false`.

### `firstCharOfEachWord(in:)`

Returns an array containing the first letter of each word in the test str.

``` swift
static func firstCharOfEachWord(in str: Str) -> [Str]
```

#### Parameters

  - str: The str to evaluate.

#### Returns

An array containing the first letter of each word in the provided str.

### `lastCharOfEachWord(in:)`

Returns an array containing the last letter of each word in the test str.

``` swift
static func lastCharOfEachWord(in str: Str) -> [Str]
```

#### Parameters

  - str: The str to evaluate.

#### Returns

An array containing the last letter of each word in the provided str.

### `isValidEmail(email:)`

Tests a str to check if it is a valid email address by using a regular expression.

``` swift
static func isValidEmail(email: Str) -> Bool
```

#### Parameters

  - email: The str that needs to be evaluated.

#### Returns

`true` if `str` is a valid email address, otherwise `false`.

### `sanitize(str:)`

Sanitizes of a str by removing all non-Alphanumeric characters (excluding whitespaces)

``` swift
static func sanitize(str: Str) -> Str
```

#### Parameters

  - str: The str that should be sanitized.

#### Returns

The sanitized str.
