# postNotifications(\_:fromNotificationCenter:)

``` swift
public func postNotifications(_ predicate: Predicate<[Notification]>, fromNotificationCenter center: NotificationCenter = .default) -> Predicate<Any>
```

# postNotifications(\_:fromNotificationCenter:)

``` swift
public func postNotifications<T>(_ notificationsMatcher: T, fromNotificationCenter center: NotificationCenter = .default) -> Predicate<Any> where T: Matcher, T.ValueType == [Notification]
```

# postNotifications(\_:fromNotificationCenter:)

``` swift
public func postNotifications(_ predicate: Predicate<[Notification]>, fromNotificationCenter center: NotificationCenter = .default) -> Predicate<Any>
```

# postNotifications(\_:fromNotificationCenter:)

``` swift
public func postNotifications<T>(_ notificationsMatcher: T, fromNotificationCenter center: NotificationCenter = .default) -> Predicate<Any> where T: Matcher, T.ValueType == [Notification]
```
