hx2go output is a normal Go module, so it builds to WebAssembly with the standard Go toolchain. Two metadata let Haxe code talk to the wasm host: `@:go.WasmImport` calls a function the host provides, and `@:go.WasmExport` exposes a Haxe function the host can call.

# Building

Set `GOOS=wasip1` and `GOARCH=wasm` when running `go build`:

```hxml
-L hx2go
--main Client
--custom-target go=output/client
--cmd GOOS=wasip1 GOARCH=wasm go -C output/client/main build -o ../../plugin.wasm .
```

The `VAR=value cmd` prefix only works in a POSIX shell. On Windows, `--cmd` goes through `cmd.exe`, so set the variables some other way, for example from a small `haxe --run` script that calls `Sys.putEnv` and then `Sys.command('go', ...)`.

The result is a WASI preview 1 module. It runs in any WASI runtime (wasmtime, wasmer, wazero, ...).

# Importing host functions

Put `@:go.WasmImport('module', 'name')` on an extern function. The host has to provide `name` in module `module`:

```haxe
@:go.WasmImport('env', 'double')
extern function double(x: Int): Int;
```

This generates:

```go
//go:wasmimport env double
func Hx_Field__client_client_fields__double(x int32) int32
```

Call it like any other Haxe function.

# Exporting functions

Put `@:go.WasmExport('name')` on a static function to expose it to the host as `name`:

```haxe
@:go.WasmExport('square')
function square(x: Int): Int {
    return x * x;
}
```

This generates:

```go
//go:wasmexport square
func Hx_Field__client_client_fields__square(x int32) int32 {
    return (x * x)
}
```

# Full example: wazero host

The plugin:

```haxe
@:go.WasmImport('env', 'double')
extern function double(x: Int): Int;

@:go.WasmExport('square')
function square(x: Int): Int {
    return x * x;
}

function main() {
    trace('client: double(21) = ${double(21)}');
}
```

The host is also Haxe, compiled to a native Go binary. It embeds [wazero](https://github.com/tetratelabs/wazero), provides `env.double`, and calls back into the plugin's `square` from inside it:

```hxml
-L hx2go
--main Host
--custom-target go=output/host
-D go-lib=github.com/tetratelabs/wazero
--cmd go -C output/host/main run . ../../plugin.wasm
```

```haxe
import go.Context;
import go.Os;
import go.Slice;
import go.UInt64;
import go.github_com.tetratelabs.Wazero;
import go.github_com.tetratelabs.wazero.api.Module;
import go.github_com.tetratelabs.wazero.imports.Wasi_snapshot_preview1;

function main() {
    var ctx = Context.background();
    var runtime = Wazero.newRuntime(ctx);
    Wasi_snapshot_preview1.mustInstantiate(ctx, runtime);

    runtime.newHostModuleBuilder('env')
        .newFunctionBuilder()
            .withFunc((ctx: go.context.Context, client: Module, x: Int) -> {
                var stack = new Slice<UInt64>(1);
                stack[0] = x;

                client.exportedFunction('square').callWithStack(ctx, stack);
                trace('host: square($x) = ${stack[0]}');

                return x * 2;
            })
            .export('double')
        .instantiate(ctx)
        .sure();

    var config = Wazero.newModuleConfig()
        .withStdout(Os.stdout)
        .withStderr(Os.stderr);

    runtime.instantiateWithConfig(
        ctx,
        Os.readFile(Sys.args()[0]).sure(),
        config
    ).sure();
}
```

Build the plugin first, then the host:

```hxml
--next
--cwd examples/wasm
Client.hxml
--next
--cwd examples/wasm
Host.hxml
```

```
Host.hx:21: host: square(21) = 441
Client.hx:10: client: double(21) = 42
```

The complete example is in [`examples/wasm`](https://github.com/go2hx/hx2go/tree/main/examples/wasm).

# Notes
- Both metadata only take string constants. Anything else is a compile error.
- `@:go.WasmExport` uses only its first parameter. The export name is independent of the Haxe name.
- A `@:go.WasmImport` function has no body in Go, so code that uses one only builds for `GOARCH=wasm`.
- Go limits which types can cross the wasm boundary. Stick to `Int`, `Float`, `Bool` and the sized `go.*` number types (`go.Int64`, `go.UInt32`, `go.Float32`, ...). `Int` maps to `int32` and `Float` to `float64`. See the Go docs for [`//go:wasmimport`](https://pkg.go.dev/cmd/compile#hdr-WebAssembly_Directives) for the full rules.