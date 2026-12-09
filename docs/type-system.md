# Type system

**Author:** Viraj Shoor

Lyca is statically typed. Every function parameter, return, and `let` binding has an explicit type. The compiler rejects the program if any expression does not match its expected type. There is no type inference beyond integer/float literals taking the type of their context, and there is no implicit conversion between named types.

## Types

```
T ::= i32 | i64 | f32 | f64 | bool | string
    | [T; N]
    | StructName
    | &T
```

`N` is a non-negative integer literal. `[i32; 2]` and `[i32; 3]` are different types.

User structs are nominal: `Point` is not interchangeable with another struct that also has `x: i32, y: i32`.

## Literal typing

- `123` has type `i32` unless the expected type is `i64`.
- An `i32` literal that does not fit in signed 32-bit is an error (`LYC201`); use an `i64` annotation.
- `1.5` has type `f64` unless the expected type is `f32`.
- `"..."` has type `string`.
- `[1, 2, 3]` has element type taken from context (the `let` annotation) or defaults to `i32` for the elements. Length must match `[T; N]`.

Context is the annotation, the parameter type, or the return type. A bare `1 + 2` in a `-> i32` function is `i32`. Mixing `i32` and `i64` is always an error.

## No coercion

These are illegal:

```lyca
let x: i64 = 1
return x          # LYC207: expected i32, found i64  (if main -> i32)

let a: i32 = 1
let b: i64 = 2
let c: i64 = a + b   # LYC221
```

`if 1:` is illegal (`LYC226`). Only `bool` is a condition. `while 1:` is `LYC227`.

There are no casts in v0. Pick one type and stay on it.

## Copy vs move

A type is **Copy** if assigning or passing it does not invalidate the source:

- Copy: `i32`, `i64`, `f32`, `f64`, `bool`, `&T`
- Move: `string`, `[T; N]`, struct types

```lyca
let a: i32 = 1
let b: i32 = a    # a is still usable

let s: string = "hi"
let t: string = s # s is moved; using s is LYC218
```

Reading a **Copy field** of a struct (`p.x` where `x: i32`) does not move `p`. Reading a **move field** marks the whole struct as moved. Indexing an array of Copy elements does not move the array; indexing an array of move elements does. Passing a field or element directly to a `&T` parameter (for example `print(p.name)`) borrows it for that call and moves nothing.

## Borrowing

`&T` is a shared, immutable borrow. `&x` is only legal when `x` is a variable name (not `p.x` or `a[i]` in v0).

```lyca
let s: string = "hi"
let r: &string = &s
```

You may also write `let r: &string = s`; the compiler inserts a borrow when the expected type is `&T` and the value has type `T`.

Call sites do the same: a parameter of type `&T` will borrow an argument of type `T` instead of moving it. That is why `print(s)` does not consume `s`.

Refs are Copy: `let r2: &string = r` copies the reference and both borrow the same owner. Owners are tracked by binding identity, so shadowing does not redirect an existing loan.

### Rules

1. **No use after move.** Once a move-type binding is moved, any use is `LYC218`.
2. **No borrow after move.** `&s` after `s` was moved is `LYC223`.
3. **No move while borrowed.** If a live `&T` points at `s`, moving `s` is `LYC219`.
4. **No mutate while borrowed.** Assigning to `s` (or to a field/index of `s`) while borrowed is `LYC220`.
5. **Immutability.** `let x` cannot be assigned; `let mut x` can, subject to (4).

### Lifetimes (v0)

Lyca does not do non-lexical lifetimes. A borrow created by `let r: &T = &s` lasts until `r` goes out of scope (end of the current indented block). Temporary borrows at a call site last for that statement only.

```lyca
def main() -> i32:
    let mut s: string = "a"
    if true:
        let r: &string = &s
        print(r)
        # s = "b"   # LYC220, r is still in scope
    s = "b"         # ok, r is gone
    print(s)
    return 0
```

There is no `&mut T` in v0. Mutation goes through the owned `let mut` binding when no borrows are live.

## Passing arguments

- Param `T` (owned, move type): the argument is moved.
- Param `T` (Copy): the argument is copied.
- Param `&T`: the argument is borrowed (explicit `&x` or implicit if it has type `T`).

Returning a move type moves the local out of the function. Returning any `&T` is rejected (`LYC224`). Reference bindings must be immutable; nested references and references stored inside structs or arrays are rejected. Mutation through a shared reference and moving non-Copy values through one are also rejected. These restrictions keep v0's lifetime model small and explicit.

Branches start from the same incoming ownership state. A value is unavailable after a branch if any path that reaches the join moved it. Returning paths do not contaminate the state of continuing paths. Moves from outer bindings inside loops are rejected (`LYC230`); borrow instead or create the value inside the loop. This is conservative: even a move followed by reinitialization in every iteration is currently rejected.

## Storage and arithmetic

Native string literals have static storage. Structs and arrays are stack values; shared references are pointers to those values. Moving an aggregate may still copy its representation; ownership is a compile-time rule, not a promise of zero-byte transfers. Fixed storage is allocated at function entry, so repeated loop iterations do not accumulate stack allocations.

Python-boundary strings are copied into storage owned by the current outer call and released when that call ends. Long calls that repeatedly produce strings retain those buffers until completion. See [Python compatibility](python-compatibility.md) for this ceiling.

Integer `+`, `-`, and `*` wrap at their declared width. Signed `/` and `%` truncate toward zero; a zero divisor or minimum signed integer divided/remaindered by `-1` raises a runtime error. Literal ranges are checked, including the negative `i32`/`i64` minima. Floating-point operations keep normal IEEE behavior; no fast-math flags are enabled. Floating `!=` is true for NaN.

Known out-of-bounds literal indices are compile errors (`LYC231`). Dynamic indices are checked before both reads and writes. Native runtime errors print a message and exit with status 1; calls through Python extensions raise Python exceptions. Large stack values and deep recursion can still exhaust the process stack.

## Disallowed in v0 (and the error)

| Attempt | Result |
|---------|--------|
| Omit a type on `let` or `def` | parse error (`LYC102`) |
| `i32` + `i64` | `LYC221` |
| `if x:` where `x: i32` | `LYC226` |
| Use `s` after `let t: string = s` | `LYC218` |
| `s = "x"` while `&s` is live | `LYC220` |
| `&p.x` | `LYC222` |
| Assign to `let x` (no `mut`) | `LYC217` |
| Two types with the same name | `LYC216` |
| `main` with params or non-`i32` return | `LYC215` |
| Missing `main` | `LYC214` |
