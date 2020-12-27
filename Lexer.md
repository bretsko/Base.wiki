# Lexer

The Lexer object tokenizes a string based on a list of regular expressions.
Each regular expression corresponds to a token. The list is evaluated from
the beginning, which results in earlier regular expressions taking
precedence over later regular expressions.

``` swift
public final class Lexer<Token>
```

Example:

``` 
enum ExampleToken {
    case symbol(Str)
    case number(Float)
}

let lexerRules: [Lexer<ExampleToken>.Rule] = [
    ("^\\s+", { _ in nil }),
    ("^\\d+", { .number(($0 as NSString).floatValue) }),
    ("^\\w+", { .symbol($0) })
]
let lexer = Lexer<ExampleToken>(rules: lexerRules)
let tokens = try? lexer.tokenize("this is the number 123")

let lexerRangedTokenRules: [Lexer<ExampleToken>.RangedTokenRule] = [
    ("^\\s+", { (_, _) in nil }),
    ("^\\d+", { (groups, _) in .number((groups[0] as NSString).floatValue) }),
    ("^\\w+", { (groups, _) in .symbol(groups[0]) })
]
let lexer2 = Lexer<ExampleToken>(rules: lexerRules)
let rangedTokens = try? lexer2.tokenize("this is the number 123")
```

## Nested Type Aliases

### `MatchGroups`

``` swift
typealias MatchGroups = [Str]
```

### `RangedTokenFactory`

``` swift
typealias RangedTokenFactory = (MatchGroups, CountableRange<Int>) -> Token?
```

### `RangedTokenRule`

``` swift
typealias RangedTokenRule = (Regex, RangedTokenFactory)
```

### `TokenFactory`

``` swift
typealias TokenFactory = (Str) -> Token?
```

### `Rule`

``` swift
typealias Rule = (Regex, TokenFactory)
```

## Initializers

### `init(_:)`

``` swift
public init(_ rules: [Rule])
```

### `init(_:)`

``` swift
public init(_ rules: [RangedTokenRule])
```

## Methods

### `tokenize(_:)`

Tokenizes a string based on a list of regular expression patterns.

``` swift
func tokenize(_ string: Str) -> [Token]
```

#### Parameters

  - string: The string to tokenize.

#### Returns

Array of tokens.

### `createToken(with:rangedTokenFactory:groups:tokenRange:)`

``` swift
private func createToken(with tokenFactory: TokenFactory?, rangedTokenFactory: RangedTokenFactory?, groups: [Str], tokenRange: CountableRange<Int>) -> Token?
```

### `createToken(with:groups:tokenRange:)`

``` swift
private func createToken(with factory: TokenFactory, groups: [Str], tokenRange: Range<Int>) -> Token?
```
