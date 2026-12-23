# Defines

Add these to your `.hxml`. They only apply when compiling with `--custom-target go=...`.

## Building and running

| Define | Effect |
| --- | --- |
| `-D go-run` | Run the program after compiling |
| `-D go-build` | Build an executable into `<output>/main` |
| `-D go-build=path` | Build to `path`, relative to where you run `haxe`. Include `.exe` yourself on Windows |
| `-D go-os=X` | Target OS (`GOOS`) |
| `-D go-arch=X` | Target architecture (`GOARCH`) |

For example, to build a Windows executable from any platform:

```hxml
-D go-os=windows
-D go-arch=amd64
-D go-build=bin/game.exe
```

Run `go tool dist list` for all valid OS and architecture pairs. `go-os` and `go-arch` also apply to `--cmd` and to `go-lib` externs.

To pass program arguments or extra Go flags, use `--cmd` instead:

```hxml
--cmd go -C output/main run . arg1 arg2
```

## Libraries

| Define | Effect |
| --- | --- |
| `-D go-lib=path` | Generate externs for a Go package, can be repeated. See [[Externs]] |
| `-D go-cgo` | Run cgo during extern generation |

## Output

| Define | Effect |
| --- | --- |
| `-D go-package=name` | Go package and module name, instead of `main` |
| `-D go-no-entry` | No `func main()`, the package starts from `func init()` |
| `-D go-single-file` | Output a single Go file |
| `-D go-sourceline-comments` | Add source line comments to the output |
| `-D go-no-sourcemap` | Report Go positions instead of Haxe ones. See [[Debugging & Profiling]] |

## Profiling

See [[Debugging & Profiling]].

| Define | Effect |
| --- | --- |
| `-D go-profile` | Write CPU and heap profiles of your program |
| `-D go-times` | Print how long each compiler phase takes |

## Compiler

Mostly useful when working on hx2go itself.

| Define | Effect |
| --- | --- |
| `-D go-no-cache` | Disable the incremental cache |
| `-D go-rebuild` | Rebuild the hx2go compiler |
| `-D go-no-rebuild` | Don't rebuild the compiler, even if it's out of date |
| `-D go-no-bootstrap` | Run the compiler through Haxe instead of the Go binary |