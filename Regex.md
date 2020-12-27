# Regex

Convenience class for easier use of NSRegex

``` swift
public struct Regex
```

Example:

``` 
Regex("he[l]+").isMatch("hello")
let regex: Regex = "he[l]+o"
regex.isMatch("hello")
"hello".matches(regex: regex)
"hello".matches(regex: "he[l]+o")

let regex2: Regex = "([0123456789]+)\\.([0123456789]+)"
regex2.numberOfMatches("313.145192653 1.78")
let matches = regex2.match("3.145192653 1.78 2.41")
"3.145192653 1.78 2.41".match(regex: "([0123456789]+)\\.([0123456789]+)")

switch "This is a test" {
case Regex("This is a .*"):
    print("It is indeed.")
    break
    ...
}

let regex3 = Regex("(\\w+)=(\\d+)")
let a = regex3.replaceMatches(in: "123 456 789", template: "($0)")
let b = regex3.replaceMatches(in: "a=123 b=456 c=789", template: "($1: $2)")
```

## Inheritance

[`HasDescrP`](/HasDescrP)

## Nested Type Aliases

### `UnicodeScalarLiteralType`

``` swift
typealias UnicodeScalarLiteralType = StringLiteralType
```

### `ExtendedGraphemeClusterLiteralType`

``` swift
typealias ExtendedGraphemeClusterLiteralType = StringLiteralType
```

## Initializers

### `init(_:_:)`

``` swift
init(_ pattern: Str, _ options: NSRegex.Options = [])
```

### `init(unicodeScalarLiteral:)`

``` swift
init(unicodeScalarLiteral value: UnicodeScalarLiteralType)
```

### `init(extendedGraphemeClusterLiteral:)`

``` swift
init(extendedGraphemeClusterLiteral value: ExtendedGraphemeClusterLiteralType)
```

### `init(stringLiteral:)`

``` swift
init(stringLiteral value: StringLiteralType)
```

## Properties

### `isValid`

``` swift
var isValid: Bool
```

### `descr`

``` swift
var descr: Str
```

## Methods

### `isMatch(_:options:)`

Checks if string matches pattern.

``` swift
func isMatch(_ string: Str, options: NSRegex.MatchingOptions = []) -> Bool
```

Examples:

``` 
Regex("he[l]+").isMatch("hello")

let regex: Regex = "he[l]+o"
regex.isMatch("hello")
```

#### Parameters

  - string: Str to match.
  - options: Regular expression matching options.

#### Returns

Returns `true` if string matches pattern, else `false`.

### `numberOfMatches(_:inRange:options:)`

Returns the number of matches for this pattern in the string.

``` swift
func numberOfMatches(_ string: Str, inRange: CountableRange<Int>? = nil, options: NSRegex.MatchingOptions = []) -> Int
```

#### Parameters

  - string: Str to match.
  - inRange: Restrict matching to this part of the string. Defaults to entire string.
  - options: Regular expression matching options.

#### Returns

The number of matches for this pattern in the string.

### `match(_:inRange:options:)`

Matches pattern with a string and return the matches.

``` swift
func match(_ string: Str, inRange: CountableRange<Int>? = nil, options: NSRegex.MatchingOptions = []) -> [[Str]]
```

#### Parameters

  - string: Str to match.
  - inRange: Restrict matching to this part of the string. Defaults to entire string.
  - options: Regular expression matching options.

#### Returns

The matches.

### `firstMatch(in:inRange:options:)`

Returns the first match from the string.

``` swift
func firstMatch(in string: Str, inRange: CountableRange<Int>? = nil, options: NSRegex.MatchingOptions = []) -> ([Str], CountableRange<Int>)?
```

#### Parameters

  - string: Str to match.
  - inRange: Restrict matching to this part of the string. Defaults to entire string.
  - options: Regular expression matching options.

#### Returns

Returns the first match from the string.

### `rangeOfFirstMatch(in:inRange:_:)`

Returns the range of the first match from the string.

``` swift
func rangeOfFirstMatch(in string: Str, inRange: CountableRange<Int>? = nil, _ options: NSRegex.MatchingOptions = []) -> Range<Int>?
```

#### Parameters

  - string: Str to match.
  - inRange: Restrict matching to this part of the string. Defaults to entire string.
  - options: Regular expression matching options.

#### Returns

Returns the range of the first match from the string.

### `replaceMatches(in:template:inRange:options:)`

Returns a new string where the matches in the string have been replaced
with a substring generated from a template.

``` swift
func replaceMatches(in string: Str, template: Str, inRange: CountableRange<Int>? = nil, options: NSRegex.MatchingOptions = []) -> Str
```

#### Parameters

  - string: Str to match.
  - template: Template to use when replacing substrings.
  - inRange: Restrict matching to this part of the string.
  - options: Regular expression matching options.

#### Returns

Returns a new string where the matches in the string have been replaced with a substring generated from a template.

### `enumerateMatches(in:inRange:options:action:)`

Enumerates the pattern matches in the string.

``` swift
func enumerateMatches(in string: Str, inRange: CountableRange<Int>? = nil, options: NSRegex.MatchingOptions = [], action: (_ match: [Str]) -> Void)
```

#### Parameters

  - string: Str to match.
  - inRange: Restrict matching to this part of the string.
  - options: Regular expression matching options.
  - action: Closure to call for each match in the string.
