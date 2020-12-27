# BadInstructionException

<dl>
<dt><code>arch(x86_64)</code></dt>
<dd>

Without Mach exceptions or the Objective-C runtime, there's nothing to put in the exception object. It's really just a boolean – either a SIGILL was caught or not.

``` swift
public class BadInstructionException
```

</dd>
</dl>

## Inheritance

`NSException`, `NSException`, `NSException`

## Initializers

### `init?(coder:)`

<dl>
<dt><code>(os(macOS) || os(iOS)) && arch(x86_64)</code></dt>
<dd>

``` swift
required public init?(coder aDecoder: NSCoder)
```

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>(os(macOS) || os(iOS)) && arch(x86_64)</code></dt>
<dd>

``` swift
required public init?(coder aDecoder: NSCoder)
```

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>(os(macOS) || os(iOS)) && arch(x86_64)</code></dt>
<dd>

``` swift
required public init?(coder aDecoder: NSCoder)
```

</dd>
</dl>

## Methods

### `receiveReply(_:)`

<dl>
<dt><code>(os(macOS) || os(iOS)) && arch(x86_64)</code></dt>
<dd>

An Objective-C callable function, invoked from the `mach_exc_server` callback function `catch_mach_exception_raise_state` to push the `raiseBadInstructionException` function onto the stack.

``` swift
@objc(receiveReply) public class func receiveReply(_ value: NSValue) -> NSNumber
```

</dd>
</dl>

### `receiveReply(_:)`

<dl>
<dt><code>(os(macOS) || os(iOS)) && arch(x86_64)</code></dt>
<dd>

An Objective-C callable function, invoked from the `mach_exc_server` callback function `catch_mach_exception_raise_state` to push the `raiseBadInstructionException` function onto the stack.

``` swift
@objc(receiveReply) public class func receiveReply(_ value: NSValue) -> NSNumber
```

</dd>
</dl>

### `receiveReply(_:)`

<dl>
<dt><code>(os(macOS) || os(iOS)) && arch(x86_64)</code></dt>
<dd>

An Objective-C callable function, invoked from the `mach_exc_server` callback function `catch_mach_exception_raise_state` to push the `raiseBadInstructionException` function onto the stack.

``` swift
@objc(receiveReply) public class func receiveReply(_ value: NSValue) -> NSNumber
```

</dd>
</dl>
