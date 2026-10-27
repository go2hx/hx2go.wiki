# Debugging / Profiling

## Source maps

Generated Go is annotated with `//line` directives that point back to your `.hx` files. These are on by default. Because the Go toolchain honours them, anything that reports a position will show the Haxe file and line instead of the generated Go:

- panics and stack traces
- delve breakpoints and stepping
- pprof profiles
- `go vet` and compiler errors in the generated code

Directives are emitted per statement. After each top-level declaration the position is reset to the Go file, so runtime and glue code that has no Haxe source still points at real Go lines.

```hxml
-D go-no-sourcemap   # disable, everything reports Go positions
```

Turn them off when you're debugging the generated Go itself rather than your program, for example when chasing a codegen bug.

## Debugging

Debugging goes through [delve](https://github.com/go-delve/delve), the standard Go debugger. Thanks to the source maps you can set breakpoints in `.hx` files, step through Haxe code, and step into Go code (libraries, the runtime) in the same session.

Install delve:

```sh
go install github.com/go-delve/delve/cmd/dlv@latest
```

### VS Code

1. Install the [Go extension](https://marketplace.visualstudio.com/items?itemName=golang.go).
2. Add `.vscode/launch.json`, pointing `program` at the generated module:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "hx2go: debug",
            "type": "go",
            "request": "launch",
            "mode": "debug",
            "program": "${workspaceFolder}/output/main",
            "cwd": "${workspaceFolder}"
        }
    ]
}
```

3. Build with Haxe, set breakpoints in your `.hx` files, then press F5.

### Zed

Add `.zed/debug.json`:

```json
[
  {
    "label": "hx2go: debug",
    "adapter": "Delve",
    "request": "launch",
    "mode": "debug",
    "program": ".",
    "cwd": "${ZED_WORKTREE_ROOT}/output/main",
    "args": [],
    "env": {}
  }
]
```

### Command line

```sh
cd output/main
dlv debug .
```

```
(dlv) break /abs/path/to/src/Main.hx:12
(dlv) continue
(dlv) locals
```

### What you'll see

- **Locals** keep their Haxe names. Compiler temporaries introduced by the normaliser also show up, as extra locals.
- **Class instances** are Go structs. Fields are reachable through the struct, and methods dispatch through a `VTable` field.
- **`Array<T>`** is an `HxArray[T]` interface. Expand it to reach the backing slice in `data`.
- **`Dynamic`** values appear as `any`.

The repository's own `testbed` config (`output/testbed/main`) is a working reference for both editors.

<img width="1538" height="420" alt="image" src="https://github.com/user-attachments/assets/5837ed5f-39f6-41ff-9566-596c5d69c114" />

## Profiling your program

```hxml
-D go-profile
```

With this define, the generated `main()` starts a CPU profile before your `main` runs and stops it after the event loop finishes. It then writes:

- `cpu.pprof`, the CPU profile
- `mem.pprof`, a heap profile taken at exit

Both files are written to the **current working directory** of the process, not to the output directory. Their paths are printed when the program finishes.

Open one in the interactive viewer:

```sh
go tool pprof -http=:8080 cpu.pprof
```

Because of the source maps, functions and lines in the profile point at your Haxe sources.

The profile is only written if `main` returns normally. An uncaught exception or a panic skips the stop hook, and you get no profile. To profile only part of a program, or to grab an extra heap snapshot, call the helper directly:

```haxe
go.haxe.HxProfile.writeHeap('after-load');   // writes after-load.pprof
```

Since the full Go standard library is available, you can also use `go.runtime.Pprof` yourself for custom setups, such as goroutine or block profiles, or serving `net/http/pprof`.

See the Go team's [pprof blog post](https://go.dev/blog/pprof) for how to read profiles.

## Profiling the compiler

```hxml
-D go-times
```

This prints a timing breakdown of the hx2go compile itself, per phase (HXB load, normalising, passes, writing) and per compiler pass. Entries too small to matter are collapsed into a misc row. Use it to find out why a build is slow, not why your program is.

The total `hx2go took ...ms` line is always printed.