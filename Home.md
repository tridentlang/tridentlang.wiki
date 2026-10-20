# Trident

**Trident** is an _imperative_, _general-purpose_, _statically typed_ programming language designed for **software systems**.

## Philosophy

I believe that code should be as organic as the nature that inspires it, and this should be reflected in code while reading it. That is why I chose C as an inspiration: despite having hidden and unexpected behaviors, C reads clearly regarding the intent of the programmer.

Trident is designed to be expressive with its syntax and natural to read while having ergonomic features. Trident is created from a deep love of C, so it is not a C alternative; rather, I envision Trident to be used **alongside** C, not in place of C.

## Design

### Paradigm

Trident is an **Object-Based Programming (OBP)** language, not to be confused with Object-Oriented Programming (OOP).

Being a component-based language, Trident does not support classic OOP features like classes, namespaces, or inheritance. Instead, it takes a different path utilizing modules and visibility qualifiers for name resolution and interfaces.

### Memory & Safety

Trident is designed with memory management in mind, providing explicit handling for nullability and optionals. The standard library explicitly avoids hidden allocations; memory is entirely handled by the user, making allocation explicit so that a programmer is never caught unaware by hidden allocations that require freeing.

### Core Architectural Advantages

- **No Hidden Costs**: Without virtual method tables, dynamic dispatch, or inheritance casting, every function call is statically known at compile time.
- **Cache Friendly**: Structs with plain data lay out linearly in memory, maximizing CPU cache utilization.
- **No "The Fragile Base Class" Problem**: Programmers never have to worry about changing a base struct breaking a deep inheritance tree because there are no inheritance hierarchies.

Trident shares the exact same architectural lineage as C.

## Features

- Explicit user-system level recoverable/fatal faults.
- Errors and functions as first-class types.
- Strict explicitness throughout the syntax.
- Support for meta-types (compile-time-only `type` parameters like `func sizeof(type T)` for layout introspection, avoiding runtime bloat).
- No hidden control flows.
- Allocation and allocator-aware design.

## Tooling

Trident tooling is very minimal and only has things that are openionated.

### LSP - NO-PLANS!

The compiler is enough to output structured error diagnostics.

### Build system

Everything lives in the config file (build.conf). It handles nested projects explicitly and deterministically without magic package managers or dynamic dependency resolution.

### Formator

Zero configuration flags. There is only one correct way to format Trident code. If it doesn't match the canonical form, the toolchain formats it to the canonical form.

### Documentation

Instead of external manual header files and documentation generation, the compiler itself parses dedicated doc-comments and automatically generates clean interface definition files and documentation artifacts straight from the source.
