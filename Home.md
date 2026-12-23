# hx2go

A Go target for Haxe. Write Haxe, get a Go module you build with the standard `go` toolchain.

hx2go plugs into Haxe 5 via `--custom-target`, no forked compiler. Haxe emits an HXB archive, hx2go reads it and writes Go. The compiler is written in Haxe and self-hosts: by default it runs as a bootstrapped Go binary of itself.

> ⚠️ **Experimental.** Expect rough edges and breaking changes.

## Quick start

Requirements: Haxe `5.0.0-preview.1+957b2c7` nightly or newer, Go 1.27 or newer.

```sh
haxelib git hx2go https://github.com/go2hx/hx2go
```

```hxml
-L hx2go
-main Main
# optional: --xml is needed if using haxe.rtti
--xml output/target.xml
--custom-target go=output
-D go-run
```

```haxe
function main() {
    trace('Hello from Haxe, running on Go!');
}
```

The first build bootstraps the compiler into `output/bootstrap/main` inside the hx2go install, so it takes longer. Later builds reuse that binary until the compiler source goes stale.

## Building and cross-compiling

| Define | Effect |
| --- | --- |
| `-D go-run` | Run the program after compiling |
| `-D go-build` | Build an executable into `output/main` |
| `-D go-build=path` | Build to `path`, relative to where you run `haxe`. Include `.exe` yourself on Windows |
| `-D go-os=X` | Target OS (`GOOS`) |
| `-D go-arch=X` | Target architecture (`GOARCH`) |

```hxml
-D go-os=windows
-D go-arch=amd64
-D go-build=bin/game.exe
```

`go-os` and `go-arch` also apply to `--cmd`. Run `go tool dist list` for all valid pairs. To pass program arguments or extra Go flags, use `--cmd go -C output/main ...`.