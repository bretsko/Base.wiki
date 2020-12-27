# threadSingleton(\_:)

``` swift
public func threadSingleton<T: AnyObject>(_ create: () -> T) -> T
```

## Parameters

  - create: create routine used the first time you are about to create the object in thread.

## Returns

instance of the object for caller's thread.
