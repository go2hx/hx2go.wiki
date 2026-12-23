This page contains everything you need to know about externs.

# Automatic Generation

hx2go generates externs for Go packages itself, so you will rarely need to write them by hand.

Add the package to your `.hxml`:

```hxml
-D go-lib=github.com/guptarohit/asciigraph
```

Run the build once. The externs are generated during compilation, so they don't exist until the first run. Then import them:

```haxe
import go.github_com.guptarohit.Asciigraph;

function main() {
    var data: Array<Float> = [3, 4, 9, 6, 2, 4, 5, 8, 5, 10, 2, 7, 2, 5, 6];
    var graph: String = Asciigraph.plot(data);
    trace('\n' + graph);
}
```

`-D go-lib` can be repeated, once per package. Import paths are mapped by replacing `.` and `/` in the module path, so `github.com/hajimehoshi/ebiten/v2` becomes `go.github_com.hajimehoshi.ebiten.v2`. Externs are generated for the platform set by `-D go-os` and `-D go-arch`, or your own if unset. Set them for packages that only exist on one platform, such as `golang.org/x/sys/windows/registry`.

The Go standard library is already shipped as externs under `go.*` (`go.Bufio`, `go.io.Reader`, `go.net.Http`, …). These are also the best reference for how a hand-written extern should look.

# Manually Writing Externs

Every extern is an `extern class` or `extern typedef` tagged with `@:go.Type`. That metadata tells hx2go which Go identifier the type maps to and which packages to import.

## `@:go.Type`

```haxe
@:go.Type({
    name: 'Reader',
    instanceName: 'bufio.Reader',
    imports: ['bufio'],
    topLevel: false,
    pascalCase: true
})
```

| Option | Default | Meaning |
| --- | --- | --- |
| `name` | - | Prefix for static access: `Name.Field`. For a package class this is the package identifier. |
| `instanceName` | `name` | The Go type written in type positions (variables, arguments, fields). Usually `pkg.Type`. |
| `imports` | `[]` | Go import paths added to any file that uses this type. |
| `topLevel` | `false` | Drop the `Name.` prefix and emit bare identifiers. Used for builtins. |
| `pascalCase` | `true` | Convert Haxe field names to PascalCase (`newReader` to `NewReader`), useful if you want to avoid @:native while keeping Haxe naming conventions. |

`@:native('GoName')` on a field overrides the name used for that field. instanceName will be the same as name if left unspecified. Only name needs a value defined.

## Package-level functions, vars and constants

A Go package becomes one extern class of statics. `name` is the package identifier and `imports` is its import path:

```haxe
package go.github_com.guptarohit;

@:go.Type({ name: 'asciigraph', instanceName: 'asciigraph.asciigraph', imports: ['github.com/guptarohit/asciigraph'] })
extern class Asciigraph {

    @:native('Plot') static function plot(series: go.Slice<go.Float64>): String;

}
```

`Asciigraph.plot(data)` compiles to `asciigraph.Plot(data)`.

Constants and package vars are written the same way as functions:

```haxe
@:native('MaxScanTokenSize') static var maxScanTokenSize: go.GoInt;
```

## Structs

A struct becomes an extern class with instance fields and methods. Add `@:structInit` and a constructor that takes the fields as optional arguments, so the struct can be built from Haxe:

```haxe
package go.bufio;

@:structInit
@:go.Type({ name: 'ReadWriter', instanceName: 'bufio.ReadWriter', imports: ['bufio'] })
extern class ReadWriter {

    @:native('Reader') var reader: go.Pointer<go.bufio.Reader>;
    @:native('Writer') var writer: go.Pointer<go.bufio.Writer>;

    function new(reader: go.Pointer<go.bufio.Reader> = null, writer: go.Pointer<go.bufio.Writer> = null);

    @:native('Flush') function flush(): go.Error;

}
```

Constructors in Go are ordinary package functions, so they go on the package class and return a `go.Pointer<T>`:

```haxe
@:native('NewReader') static function newReader(rd: go.io.Reader): go.Pointer<go.bufio.Reader>;
```

## Interfaces

An interface is an `extern typedef` with the method set:

```haxe
package go.io;

@:go.Type({ name: 'Reader', instanceName: 'io.Reader', imports: ['io'] })
extern typedef Reader = {
    @:native('Read') function read(p: go.Slice<go.Byte>): go.Result<go.GoInt>;
}
```

To have a Haxe class implement a Go interface, see [[Implementing Go Interfaces]].

## Generics

Type parameters on the extern are appended to `instanceName`:

```haxe
@:go.Type({ name: 'List', instanceName: 'list.List', imports: ['example.com/list'] })
extern class List<T> {
    public function new(...items: T);
}

function main() {
    var m = new List(1, 2, 3);
}
```

`List<Int>` is written as `list.List[int32]`.

## Multiple return values

Go functions that return `(T, error)` map to `go.Result<T>`:

```haxe
@:native('ReadString') function readString(delim: go.Byte): go.Result<String>;
```

```haxe
var line = reader.readString('\n'.code).sure();   // throws the error
var line = reader.readString('\n'.code) || '';    // fallback on error
var ok = reader.readString('\n'.code).isOk();
```

`!` is shorthand for `.sure()`. For a non-`error` second value use `go.Result<R, E>`. Use `.tuple()` to get `{ result, error }` back without unwrapping.

Any other multi-return maps to `go.Tuple` with `@:go.Tuple` listing the names in order:

```haxe
@:go.Tuple('line', 'isPrefix', 'err')
@:native('ReadLine') function readLine(): go.Tuple<{ line: go.Slice<go.Byte>, isPrefix: Bool, err: go.Error }>;
```

```haxe
var r = reader.readLine();
trace(r.line, r.isPrefix, r.err);
```

## Type mapping

| Go | Haxe |
| --- | --- |
| `int`, `uint`, `int64`, `float32`, … | `go.GoInt`, `go.GoUInt`, `go.Int64`, `go.Float32`, … |
| `byte`, `rune` | `go.Byte`, `go.Rune` |
| `string` | `String` |
| `bool` | `Bool` |
| `*T` | `go.Pointer<T>` |
| `[]T` | `go.Slice<T>` |
| `[N]T` | `go.GoArray<T, N>` |
| `map[K]V` | `go.Map<K, V>` |
| `chan T`, `chan<- T`, `<-chan T` | `go.Chan<T>`, `go.SendChan<T>`, `go.ReceiveChan<T>` |
| `error` | `go.Error` |
| `uintptr` | `go.UIntPtr` |
| `any` / `interface{}` | `Dynamic` |

Use the Go-sized types in extern signatures rather than `Int`/`Float`.

## Builtins and top-level identifiers
`topLevel: true` with `pascalCase: false` emits fields as bare identifiers. This is how `go.Go` exposes Go's conversions:

```haxe
@:go.Type({ topLevel: true, pascalCase: false })
extern class Go {
    @:pure static function int(x: Dynamic): GoInt;
    @:pure static function byte(x: Dynamic): Byte;
}
```

`Go.int(x)` compiles to `int(x)`.

## Type switches
Sometimes you want to use a go type switch, some libraries rely quite heavily on the usage of those. You can use ``go.Syntax.typeSwitch``. For example:

```haxe
Syntax.typeSwitch(value,
   TypeSwitch.typeCase((v: go.Error) -> trace(v)),
   TypeSwitch.defaultCase((v: Dynamic) -> {})
);
```

This will produce a go type switch, something along the lines of:

```go
switch v := value.(type) {
case error:
   fmt.Println(v)
default:
   // empty body
}
```

## Struct tags

Use `@:go.Tag` (or `@:tag`) on a field to emit a Go struct tag. This is useful with libraries like `encoding/json` or gorm. `@:go.VTableTag` puts the tag on the vtable field instead.

```haxe
@:go.Tag('json:"id"') var id: go.GoInt;
```

## If all else fails
If you need syntax that isn't otherwise available, you can use ``go.Syntax.code``:
```haxe
var n = go.Syntax.code('strings.Count({0}, {1})', s, 'a');
```

Any package used this way still needs to be imported through some extern that lists it in `imports`.