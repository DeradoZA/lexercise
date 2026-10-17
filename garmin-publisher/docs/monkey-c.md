# Monkey C Essentials

Monkey C is Garmin's language for Connect IQ apps. Its syntax will feel familiar to users of C-like and object-oriented languages, but the runtime model is its own: code targets Garmin's virtual machine and the available APIs vary by device and API level.

## Modules and imports

System APIs live beneath `Toybox`. Import modules with `using` or `import`, then qualify names through the module. Modules can hold classes, functions, and variables; they are not just class namespaces.

```monkeyc
using Toybox.System;

function logReady() as Void {
    System.println("Ready");
}
```

## Types and runtime checks

Monkey C supports type annotations, but do not assume that a type annotation guarantees every runtime value is valid. Check values at API boundaries, handle `null` where the API permits it, and use the installed compiler's diagnostics as part of the feedback loop. A call to a missing or invalid method can still fail at runtime.

Keep types precise on public functions and stateful classes. This makes intent clearer and compiler errors more useful, especially when working with SDK API signatures.

## Objects, callbacks, and memory

- Objects are heap allocated and memory is reclaimed through reference counting.
- Avoid creating unnecessary temporary objects in frequently called paths such as screen updates or sensor callbacks.
- Functions are associated with the object or module where they are defined. For callback APIs, use the documented `Method` patterns instead of assuming ordinary functions are freely interchangeable callback values.
- Do not keep references alive longer than needed; retaining a large object graph can retain its contents too.

## Containers and data modeling

Arrays and dictionaries are useful for small, flexible collections. Prefer simple, bounded data structures on devices with tight memory budgets. For durable state, choose the documented persistence API rather than expecting ordinary in-memory objects to survive app termination.

## Errors and exceptions

Treat API failure, unavailable hardware, null results, and user-denied permissions as normal runtime possibilities. Catch only errors you can handle meaningfully; otherwise record enough context to diagnose the failure. Avoid swallowing exceptions that would conceal a broken invariant.

## Working conventions

- Keep imports explicit and names qualified enough to make API ownership clear.
- Follow the project's existing naming and formatting conventions.
- Keep UI rendering predictable; move data acquisition and expensive work out of redraw paths where possible.
- Consult the API reference for availability annotations and the minimum API level of each method.

## Official sources

- [Monkey C guide](https://developer.garmin.com/connect-iq/monkey-c/)
- [Functions](https://developer.garmin.com/connect-iq/monkey-c/functions/)
- [Objects and memory](https://developer.garmin.com/connect-iq/monkey-c/objects-and-memory/)
- [Containers](https://developer.garmin.com/connect-iq/monkey-c/containers/)
- [Monkey types](https://developer.garmin.com/connect-iq/monkey-c/monkey-types/)
- [Exceptions and errors](https://developer.garmin.com/connect-iq/monkey-c/exceptions-and-errors/)
- [Annotations](https://developer.garmin.com/connect-iq/monkey-c/annotations/)
- [Coding conventions](https://developer.garmin.com/connect-iq/monkey-c/coding-conventions/)
- [Compiler options](https://developer.garmin.com/connect-iq/monkey-c/compiler-options/)
