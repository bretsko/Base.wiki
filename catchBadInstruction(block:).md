# catchBadInstruction(block:)

<dl>
<dt><code>os(tvOS) && targetEnvironment(simulator)</code></dt>
<dd>

Run the provided block. If a POSIX SIGILL is received, handle it and return a BadInstructionException (which is just an empty object in this POSIX signal version). Otherwise return nil.
NOTE:​ This function is only intended for use in test harnesses – use in a distributed build is almost certainly a bad choice. If a SIGILL is received, the block will be interrupted using a C `longjmp`. The risks associated with abrupt jumps apply here:​ most Swift functions are *not* interrupt-safe. Memory may be leaked and the program will not necessarily be left in a safe state.

``` swift
public func catchBadInstruction(block: @escaping () -> Void) -> BadInstructionException?
```

## Parameters

  - block: a function without parameters that will be run

## Returns

if an SIGILL is raised during the execution of `block` then a BadInstructionException will be returned, otherwise `nil`.

</dd>
</dl>

# catchBadInstruction(block:)

<dl>
<dt><code>arch(x86_64)</code></dt>
<dd>

Run the provided block. If a POSIX SIGILL is received, handle it and return a BadInstructionException (which is just an empty object in this POSIX signal version). Otherwise return nil.
NOTE:​ This function is only intended for use in test harnesses – use in a distributed build is almost certainly a bad choice. If a SIGILL is received, the block will be interrupted using a C `longjmp`. The risks associated with abrupt jumps apply here:​ most Swift functions are *not* interrupt-safe. Memory may be leaked and the program will not necessarily be left in a safe state.

``` swift
public func catchBadInstruction(block: @escaping () -> Void) -> BadInstructionException?
```

## Parameters

  - block: a function without parameters that will be run

## Returns

if an SIGILL is raised during the execution of `block` then a BadInstructionException will be returned, otherwise `nil`.

</dd>
</dl>

# catchBadInstruction(block:)

<dl>
<dt><code>arch(x86_64)</code></dt>
<dd>

Run the provided block. If a POSIX SIGILL is received, handle it and return a BadInstructionException (which is just an empty object in this POSIX signal version). Otherwise return nil.
NOTE:​ This function is only intended for use in test harnesses – use in a distributed build is almost certainly a bad choice. If a SIGILL is received, the block will be interrupted using a C `longjmp`. The risks associated with abrupt jumps apply here:​ most Swift functions are *not* interrupt-safe. Memory may be leaked and the program will not necessarily be left in a safe state.

``` swift
public func catchBadInstruction(block: @escaping () -> Void) -> BadInstructionException?
```

## Parameters

  - block: a function without parameters that will be run

## Returns

if an SIGILL is raised during the execution of `block` then a BadInstructionException will be returned, otherwise `nil`.

</dd>
</dl>
