# Haxe Feature Support

hx2go runs the Haxe compiler's own unit test suite (`tests/unit`) in CI. Nearly all of the test methods currently pass:

![Haxe unit tests](https://go2hx.github.io/hx2go/graph.png)

The graph updates on every commit to `main`. The repository also has its own regression tests in `tests/unit` (about 130 files).

This page lists what's supported, what's partial, and what's missing.

## Language

| Feature | Status | Notes |
| --- | --- | --- |
| Classes, inheritance, interfaces | ✅ | Compiled to structs with vtables. |
| Enums, GADTs, pattern matching | ✅ | |
| Abstracts, `@:op`, `@:from`/`@:to` | ✅ | |
| Generics, `@:generic`, default type parameters | ✅ | |
| Anonymous structures, structural typing | ✅ | |
| Closures, `bind`, method closures | ✅ | |
| Getters/setters, properties | ✅ | |
| Optional and default arguments, rest arguments | ✅ | |
| Null safety, `??`, `??=` | ✅ | |
| Exceptions, `try`/`catch`, `haxe.Exception` | ✅ | |
| `Dynamic` | ✅ | Field access, array access, calls and binops via `HxDynamic`. |
| Coroutines | ❌ | Not supported yet. |

## Standard library

| Module | Status | Notes |
| --- | --- | --- |
| `Std`, `Math`, `StringTools`, `StringBuf` | ✅ | |
| `String`, unicode | ✅ | |
| `Array`, `haxe.ds.*` (`StringMap`, `IntMap`, `ObjectMap`, `Vector`, `Int64Map`) | ✅ | |
| `haxe.Int64` | ✅ | |
| `haxe.io.Bytes`, `BytesBuffer`, `FPHelper` | ✅ | |
| `haxe.Json`, `haxe.Serializer`/`Unserializer` | ✅ | Cross-target serialisation compatible. |
| `Xml`, `haxe.Template` | ✅ | |
| `haxe.Resource` | ✅ | |
| `haxe.rtti` | ✅ | Requires `--xml`. |
| `Date` | ✅ | |
| `Reflect`, `Type` | ✅ | |
| `EReg` | ⚠️ | See below. |
| `Sys` | ⚠️ | `Sys.command` only prints output once the command finishes, and not at all if it fails. `Sys.cpuTime` returns wall time. |
| `sys.FileSystem`, `sys.io.File`, `FileInput`, `FileOutput` | ✅ | |
| `sys.io.Process` | ✅ | |
| `sys.net.Host`, `Socket` | ✅ | |
| `sys.thread.*` | ✅ | See [[Concurrency]]. |
| `sys.ssl`, `sys.db`, `sys.net.UdpSocket` | ❌ | No Go implementation yet. |
| `haxe.EventLoop`, `haxe.Timer` | ✅ | The main loop runs after `main()` returns. |
| `haxe.atomic.AtomicInt` | ✅ | |
| `haxe.GcFinalizer` | ✅ | |
| `haxe.Http` | ✅ | Uses Go's `net/http`. |

### EReg

`EReg` uses Go's `regexp` package (RE2), not PCRE:

- **Not supported:** lookahead and lookbehind (`(?=`, `(?!`, `(?<=`, `(?<!`), backreferences (`\1`), possessive quantifiers and atomic groups.
- **Supported flags:** `i`, `m`, `s`, `g`.
- **Invalid patterns don't throw.** A pattern Go can't compile leaves the `EReg` unusable, so you only find out when you first match against it.

Matching runs in linear time, so there's no catastrophic backtracking.

## Target-specific

hx2go defines `go` in its custom target, so you can branch on it:

```haxe
#if go
    go.Syntax.go(() -> work());
#else
    sys.thread.Thread.create(() -> work());
#end
```

## Reporting gaps

If something here is out of date, or you hit something missing, open an issue with a minimal `Main.hx`.