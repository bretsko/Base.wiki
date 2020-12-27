# prettyCollectionType(\_:)

Attempts to generate a pretty type string for a given value. If the value is of a Objective-C
collection type, or a subclass thereof, (e.g. `NSArray`, `NSDictionary`, etc.).
This function will return the type name of the root class of the class cluster for better
readability (e.g. `NSArray` instead of `__NSArrayI`).

``` swift
public func prettyCollectionType<T>(_ value: T) -> String
```

For values that don't have a type of an Objective-C collection, this function returns the
default type description.

## Parameters

  - value: A value that will be used to determine a type name.

## Returns

The name of the class cluster root class for Objective-C collection types, or the the `dynamicType` of the value for values of any other type.

# prettyCollectionType(\_:)

Returns the type name for a given collection type. This overload is used by Swift
collection types.

``` swift
public func prettyCollectionType<T: Collection>(_ collection: T) -> String
```

## Parameters

  - collection: A Swift `CollectionType` value.

## Returns

A string representing the `dynamicType` of the value.

# prettyCollectionType(\_:)

Attempts to generate a pretty type string for a given value. If the value is of a Objective-C
collection type, or a subclass thereof, (e.g. `NSArray`, `NSDictionary`, etc.).
This function will return the type name of the root class of the class cluster for better
readability (e.g. `NSArray` instead of `__NSArrayI`).

``` swift
public func prettyCollectionType<T>(_ value: T) -> String
```

For values that don't have a type of an Objective-C collection, this function returns the
default type description.

## Parameters

  - value: A value that will be used to determine a type name.

## Returns

The name of the class cluster root class for Objective-C collection types, or the the `dynamicType` of the value for values of any other type.

# prettyCollectionType(\_:)

Returns the type name for a given collection type. This overload is used by Swift
collection types.

``` swift
public func prettyCollectionType<T: Collection>(_ collection: T) -> String
```

## Parameters

  - collection: A Swift `CollectionType` value.

## Returns

A string representing the `dynamicType` of the value.
