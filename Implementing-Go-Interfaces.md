Haxe classes compile to Go structs whose methods go through a vtable, with Haxe-mangled names. As a result, a Haxe class doesn't satisfy a Go interface by default.

`@:go.Export` adds a Go-named method next to the Haxe one. That method forwards to the vtable, so overrides still work.

# Basic

Go interface:

```go
type Stringer interface {
    String() string
}
```

Haxe:

```haxe
class Point {
    public var x: Int;
    public var y: Int;

    public function new(x: Int, y: Int) {
        this.x = x;
        this.y = y;
    }

    @:go.Export
    public function string(): String {
        return '($x, $y)';
    }
}
```

The exported method name is the Haxe name in PascalCase, so `string` becomes `String()`.

# Multiple return values

If the Go method returns several values, return a `go.Tuple` and list its fields in order with `@:go.Tuple`. The exported method returns them as a real Go multi-return.

```haxe
@:go.Export
@:go.Tuple('screenWidth', 'screenHeight')
public function layout(outsideWidth: GoInt, outsideHeight: GoInt): Tuple<{ screenWidth: GoInt, screenHeight: GoInt }> {
    return { screenWidth: 640, screenHeight: 480 };
}
```

This generates:

```go
func (this *Game) Layout(outsideWidth int, outsideHeight int) (int, int)
```

`@:go.Export` with a `Tuple` return and no `@:go.Tuple` is a compile error. So is a `@:go.Tuple` name that isn't a field of the tuple.

# Full example: ebiten

```hxml
-D go-lib=github.com/hajimehoshi/ebiten/v2
-D go-lib=github.com/hajimehoshi/ebiten/v2/ebitenutil
```

```haxe
import go.github_com.hajimehoshi.ebiten.v2.Ebitenutil;
import go.github_com.hajimehoshi.ebiten.v2.Ebiten;
import go.github_com.hajimehoshi.ebiten.v2.Image;
import go.Pointer;
import go.GoInt;
import go.Error;
import go.Tuple;

class Game {

    public function new() {}

    @:go.Export
    public function draw(screen: Pointer<Image>): Void {
        Ebitenutil.debugPrint(screen, 'Hello, World!');
    }

    @:go.Export
    public function update(): Error {
        return null;
    }

    @:go.Export
    @:go.Tuple('screenWidth', 'screenHeight')
    public function layout(outsideWidth: GoInt, outsideHeight: GoInt): Tuple<{ screenWidth: GoInt, screenHeight: GoInt }> {
        return { screenWidth: 640, screenHeight: 480 };
    }

}

function main() {
    Ebiten.setWindowSize(640, 480);
    Ebiten.setWindowTitle('Hello, World!');
    Ebiten.runGame(new Game()).sure();
}
```

# Notes
- Exported methods are defined on the pointer receiver (`*Game`). Pass the instance itself, not a `.value` copy.
- Subclasses inherit the exported method and dispatch to their overrides.