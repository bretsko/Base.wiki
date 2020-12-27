# ElementaryFunctions

A type that has elementary functions available.

``` swift
public protocol ElementaryFunctions: AdditiveArithmetic
```

An ["elementary function"](http://en.wikipedia.org/wiki/Elementary_function) is a function built up from powers, roots,
exponentials, logarithms, trigonometric functions (sin, cos, tan) and
their inverses, and the hyperbolic functions (sinh, cosh, tanh) and their
inverses.

Conformance to this protocol means that all of these building blocks are
available as static functions on the type.

``` swift
let x: Float = 1
let y = Float.sin(x) // 0.84147096
```

There are three broad families of functions defined by `ElementaryFunctions`:

  - Exponential, trigonometric, and hyperbolic functions:
    `exp`, `expMinusOne`, `cos`, `sin`, `tan`, `cosh`, `sinh`, and `tanh`.

  - Logarithmic, inverse trigonometric, and inverse hyperbolic functions:
    `log`, `log(onePlus:)`, `acos`, `asin`, `atan`, `acosh`, `asinh`, and `atanh`.

  - Power and root functions:
    `pow`, `sqrt`, and `root`.

`ElementaryFunctions` conformance implies `AdditiveArithmetic`, so addition
and subtraction and the `.zero` property are also available.

There are two other protocols that you are more likely to want to use directly:

`RealFunctions` refines `ElementaryFunctions` and includes
additional functions specific to real number types.

`Real` conforms to `RealFunctions` and `FloatingPoint`, and is the
protocol that you will want to use most often for generic code.

## See Also:

  - `RealFunctions`

  - `Real`

## Inheritance

`AdditiveArithmetic`

## Requirements

### exp(\_:​)

The [exponential function](https:​//en.wikipedia.org/wiki/Exponential_function) e^x whose base `e` is the base of the natural logarithm.

``` swift
static func exp(_ x: Self) -> Self
```

#### See also:

  - `expMinusOne()`

  - `exp2()` (for types conforming to `RealFunctions`)

  - `exp10()` (for types conforming to `RealFunctions`)

### expMinusOne(\_:​)

exp(x) - 1, computed in such a way as to maintain accuracy for small x.

``` swift
static func expMinusOne(_ x: Self) -> Self
```

When `x` is close to zero, the expression `.exp(x) - 1` suffers from catastrophic
cancellation and the result will not have full accuracy. The `.expMinusOne(x)` function gives
you a means to address this problem.

As an example, consider the expression `(x + 1)*exp(x) - 1`.  When `x` is smaller
than `.ulpOfOne`, this expression evaluates to `0.0`, when it should actually round to
`2*x`. We can get a full-accuracy result by using the following instead:

``` 
let t = .expMinusOne(x)
return x*(t+1) + t       // x*exp(x) + (exp(x)-1) = (x+1)*exp(x) - 1
```

This re-written expression delivers an accurate result for all values of `x`, not just for
small values.

#### See also:

  - `exp()`

  - `exp2()` (for types conforming to `RealFunctions`)

  - `exp10()` (for types conforming to `RealFunctions`)

### cosh(\_:​)

The [hyperbolic cosine](https:​//en.wikipedia.org/wiki/Hyperbolic_function) of `x`.

``` swift
static func cosh(_ x: Self) -> Self
```

``` 
           e^x + e^-x
cosh(x) = ------------
               2
```

#### See also:

  - `sinh()`

  - `tanh()`

  - `acosh()`

### sinh(\_:​)

The [hyperbolic sine](https:​//en.wikipedia.org/wiki/Hyperbolic_function) of `x`.

``` swift
static func sinh(_ x: Self) -> Self
```

``` 
           e^x - e^-x
sinh(x) = ------------
               2
```

#### See also:

  - `cosh()`

  - `tanh()`

  - `asinh()`

### tanh(\_:​)

The [hyperbolic tangent](https:​//en.wikipedia.org/wiki/Hyperbolic_function) of `x`.

``` swift
static func tanh(_ x: Self) -> Self
```

``` 
           sinh(x)
tanh(x) = ---------
           cosh(x)
```

#### See also:

  - `cosh()`

  - `sinhh()`

  - `atanh()`

### cos(\_:​)

The [cosine](https:​//en.wikipedia.org/wiki/Cosine) of `x`.

``` swift
static func cos(_ x: Self) -> Self
```

For real types, `x` may be interpreted as an angle measured in radians.

#### See also:

  - `sin()`

  - `tan()`

  - `acos()`

### sin(\_:​)

The [sine](https:​//en.wikipedia.org/wiki/Sine) of `x`.

``` swift
static func sin(_ x: Self) -> Self
```

For real types, `x` may be interpreted as an angle measured in radians.

#### See also:

  - `cos()`

  - `tan()`

  - `asin()`

### tan(\_:​)

The [tangent](https:​//en.wikipedia.org/wiki/Tangent) of `x`.

``` swift
static func tan(_ x: Self) -> Self
```

For real types, `x` may be interpreted as an angle measured in radians.

#### See also:

  - `cos()`

  - `sin()`

  - `atan()`

  - `atan2(y:x:)` (for types conforming to `RealFunctions`)

``` 
          sin(x)
tan(x) = --------
          cos(x)
```

### log(\_:​)

The [natural logarithm](https:​//en.wikipedia.org/wiki/Logarithm) of `x`.

``` swift
static func log(_ x: Self) -> Self
```

#### See also:

  - `log(onePlus:)`

  - `log2()` (for types conforming to `RealFunctions`)

  - `log10()` (for types conforming to `RealFunctions`)

### log(onePlus:​)

log(1 + x), computed in such a way as to maintain accuracy for small x.

``` swift
static func log(onePlus x: Self) -> Self
```

#### See also:

  - `log()`

  - `log2()` (for types conforming to `RealFunctions`)

  - `log10()` (for types conforming to `RealFunctions`)

### acosh(\_:​)

The [inverse hyperbolic cosine](https:​//en.wikipedia.org/wiki/Inverse_hyperbolic_function) of `x`.

``` swift
static func acosh(_ x: Self) -> Self
```

``` 
cosh(acosh(x)) ≅ x
```

#### See also:

  - `asinh()`

  - `atanh()`

  - `cosh()`

### asinh(\_:​)

The [inverse hyperbolic sine](https:​//en.wikipedia.org/wiki/Inverse_hyperbolic_function) of `x`.

``` swift
static func asinh(_ x: Self) -> Self
```

``` 
sinh(asinh(x)) ≅ x
```

#### See also:

  - `acosh()`

  - `atanh()`

  - `sinh()`

### atanh(\_:​)

The [inverse hyperbolic tangent](https:​//en.wikipedia.org/wiki/Inverse_hyperbolic_function) of `x`.

``` swift
static func atanh(_ x: Self) -> Self
```

``` 
tanh(atanh(x)) ≅ x
```

#### See also:

  - `acosh()`

  - `asinh()`

  - `tanh()`

### acos(\_:​)

The [arccosine](https:​//en.wikipedia.org/wiki/Inverse_trigonometric_functions) (inverse cosine) of `x`.

``` swift
static func acos(_ x: Self) -> Self
```

For real types, the result may be interpreted as an angle measured in radians.

``` 
cos(acos(x)) ≅ x
```

#### See also:

  - `asin()`

  - `atan()`

  - `cos()`

### asin(\_:​)

The [arcsine](https:​//en.wikipedia.org/wiki/Inverse_trigonometric_functions)  (inverse sine) of `x`.

``` swift
static func asin(_ x: Self) -> Self
```

For real types, the result may be interpreted as an angle measured in radians.

``` 
sin(asin(x)) ≅ x
```

#### See also:

  - `acos()`

  - `atan()`

  - `sin()`

### atan(\_:​)

The [arctangent](https:​//en.wikipedia.org/wiki/Inverse_trigonometric_functions)  (inverse tangent) of `x`.

``` swift
static func atan(_ x: Self) -> Self
```

For real types, the result may be interpreted as an angle measured in radians.

``` 
tan(atan(x)) ≅ x
```

#### See also:

  - `acos()`

  - `asin()`

  - `atan2()` (for types conforming to `RealFunctions`)

  - `tan()`

### pow(\_:​\_:​)

exp(y \* log(x)) computed with additional internal precision.

``` swift
static func pow(_ x: Self, _ y: Self) -> Self
```

#### See also:

  - `sqrt()`

  - `root()`

### pow(\_:​\_:​)

`x` raised to the nth power.

``` swift
static func pow(_ x: Self, _ n: Int) -> Self
```

#### See also:

  - `sqrt()`

  - `root()`

### sqrt(\_:​)

The [square root](https:​//en.wikipedia.org/wiki/Square_root) of `x`.

``` swift
static func sqrt(_ x: Self) -> Self
```

#### See also:

  - `pow()`

  - `root()`

### root(\_:​\_:​)

The nth root of `x`.

``` swift
static func root(_ x: Self, _ n: Int) -> Self
```

#### See also:

  - `pow()`

  - `sqrt()`
