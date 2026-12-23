# Calling Haxe from Go
 
You can compile Haxe code to a Go package and import it in an existing Go project. This is useful when you want to share logic with other Haxe targets, or move a Go project to Haxe one part at a time.
 
The complete example is in [`examples/embed`](https://github.com/go2hx/hx2go/tree/main/examples/embed).
 
# 1. Write the Haxe class
 
`@:go.Export` gives a method a normal Go name, so `getTotal` becomes `GetTotal`.
 
```haxe
import go.Error;
import go.Errors;
 
class Pricing {
 
    var total: Float = 0;
 
    public function new() {}
 
    @:go.Export
    public function add(price: Float, quantity: Int): Error {
        if (quantity < 1) {
            return Errors._new("Invalid quantity!");
        }
 
        total += price * quantity;
 
        return null;
    }
 
    @:go.Export
    public function getTotal(): Float {
        return total > 100 ? total * 0.9 : total; // 10% off above 100
    }
 
    @:go.Export
    public function describe(customer: String): String {
        return '$customer pays ${getTotal()}';
    }
 
}
 
function main() {}
```
 
# 2. Compile it to a package
 
```hxml
-L hx2go
--main Pricing
-D go-package=pricing
-D go-no-entry
--custom-target go=output
--cmd go run .
```
 
- `go-package` sets the package name. A Go program can't import a package called `main`, which is the default.
- `go-no-entry` leaves out `func main()`. The Haxe code sets itself up when the package is imported.
- `--cmd go run .` runs your own Go program, not the generated package.
 
# 3. Add it to go.mod
 
The generated package is its own Go module, so point to it with `replace`:
 
```
module shop
 
go 1.27.4
 
require pricing v0.0.0
 
replace pricing => ./output/main
```
 
# 4. Use it from Go
 
```go
package main
 
import (
	"fmt"
	"pricing"
)
 
func must(err error) {
	if err != nil {
		panic(err)
	}
}
 
func main() {
	cart := pricing.Hx_Obj_pricing_CreateInstance()
	must(cart.Add(40, 2))
	must(cart.Add(25, 2))
 
	fmt.Println("total:", cart.GetTotal())
	fmt.Println(cart.Describe("John"))
 
	if err := cart.Add(10, 0); err != nil {
		fmt.Println("error:", err)
	}
}
```
 
Run it:
 
```sh
haxe Pricing.hxml
```
 
```
total: 117
John pays 117
error: Invalid quantity!
```
 
# Errors and exceptions
 
Return a `go.Error` from exported methods instead of throwing.
 
Go has no exceptions, so hx2go compiles `throw` to Go's `panic`:
 
```haxe
throw 'Invalid quantity!';
```
 
```go
panic(Hx_Field_haxe_exception_thrown("Invalid quantity!")) // simplified
```
 
Inside Haxe this works as you would expect, because `try`/`catch` catches the panic. If nothing in Haxe catches it, it continues into the Go code that made the call. Go code rarely expects that, and an unhandled panic stops the whole program:
 
```
panic: Invalid quantity!
 
goroutine 1 [running]:
...
exit status 2
```
 
Nothing in the method's signature warns the Go caller either. A returned error is visible in the signature, and the caller decides what to do with it:
 
| Haxe | Go signature | When it fails |
| --- | --- | --- |
| `throw` in a `Void` method | `Add(price float64, quantity int32)` | Panics |
| Returns `go.Error` | `Add(price float64, quantity int32) error` | Returns an error |
 
Return `null` for success, which Go sees as `nil`.
 
If the Haxe code you call can throw, catch it at the edge and return an error:
 
```haxe
@:go.Export
public function load(path: String): Error {
    try {
        parse(path); // may throw
        return null;
    } catch (e: haxe.Exception) {
        return Errors._new(e.message);
    }
}
```
 
To return a value and an error, use a tuple. Go sees it as `(float64, error)`:
 
```haxe
@:go.Export
@:go.Tuple('value', 'err')
public function lookup(name: String): go.Tuple<{ value: Float, err: Error }> {
    if (name == '') {
        return { value: 0, err: Errors._new('missing name') };
    }
        
    return { value: 1.5, err: null };
}
```
 
<img width="817" height="87" alt="image" src="https://github.com/user-attachments/assets/fa4c2f77-3aa0-4038-86fc-1d74a7cbbe30" />

See [[Implementing Go Interfaces]] for more about `@:go.Tuple`.
 
# Names in Go
 
`@:go.Export` only works on instance methods. Everything else uses its generated name:
 
| Haxe | Go |
| --- | --- |
| `new Pricing()` | `pricing.Hx_Obj_pricing_CreateInstance()` |
| The type `Pricing` | `*pricing.Hx_Obj_pricing` |
| Method with `@:go.Export` | `cart.GetTotal()` |
| Static function `Pricing.parse()` | `pricing.Hx_Field_pricing_parse()` |
| `new shop.Calc()`, in a Haxe package | `Hx_Obj_shop_calc_CreateInstance()` |
 
If you use these names in many places, wrap them in a small Go file of your own. Then only that file has to change if hx2go changes its naming.
 
# Types
 
| Haxe | Go |
| --- | --- |
| `Int` | `int32` |
| `Float` | `float64` |
| `String` | `string` |
| `go.Slice<T>` | `[]T` |
| `Array<T>` | `HxArray[T]` |
 
Use `go.Slice<T>` instead of `Array<T>` in exported methods, so Go code can pass and receive normal slices. Avoid optional arguments there too, since they don't map to a plain Go type.
 
# Good to know
 
- **`main()` is not called.** `--main` is only needed to tell Haxe where to start compiling.
- **Timers need the event loop.** If your Haxe code uses `haxe.Timer`, call `pricing.Hx_Loop()` from Go. It returns once there is nothing left to run.
- **Missing go.sum entry.** Some Haxe classes, such as `Sys`, need extra Go modules. If Go reports a missing `go.sum` entry, run `go mod tidy` in your own project.
