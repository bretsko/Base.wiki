# doubleForLoop(\_:\_:)

let seasons = \["winter", "spring", "summer", "fall"\]
for (year, season) in doubleForLoop(1900...2020, seasons) {
// ...
}

``` swift
public func doubleForLoop<T1: Sequence, T2: Collection>(_ s1: T1, _ s2: T2) -> Product2<T1, T2>
```

Is equivalent to:
for years in 1900...2020 {
for season in seasons {
// ...
}
}
