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
--cmd go -C output/main run .
```

```haxe
function main() {
    trace('Hello from Haxe, running on Go!');
}
```

The first build bootstraps the compiler into `output/bootstrap/main` inside the hx2go install, so it takes longer. Later builds reuse that binary until the compiler source goes stale.