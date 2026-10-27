Three types hold sequences:

| Haxe | Go | Notes |
| --- | --- | --- |
| `Array<T>` | `HxArray[T]` | Runtime interface, normally backed by `*HxArrayImpl[T]` wrapping a `[]T`. |
| `go.Slice<T>` | `[]T` | Plain Go slice. |
| `go.GoArray<T, N>` | `[N]T` | Fixed size, value type. |

# Conversions

All of these are implicit:

| From / To | Shares memory? |
| --- | --- |
| `GoArray<T, N>` to `Slice<T>` | **Yes.** Compiles to `a[:]`. |
| `Slice<T>` to `Array<T>` | **No.** The elements are copied into a new array. |
| `Array<T>` to `Slice<T>` | **Yes.** Returns the array's backing slice, until the array reallocates. |
| `String` to `Slice<Byte>` | **No.** Go string conversion copies. |

# Example

```haxe
import go.GoArray;
import go.Slice;
import go.Byte;
import go.crypto.Sha256_;

function main() {
    var fixed: GoArray<Byte, 32> = Sha256_.sum256('Hello, World!');
    var slice: Slice<Byte> = fixed;   // shares with fixed
    var array: Array<Byte> = slice;   // copy

    array[0] = 111;
    trace(fixed[0], slice[0], array[0]);   // 223, 223, 111

    slice[0] = 1;
    trace(fixed[0], slice[0], array[0]);   // 1, 1, 111
}
```

`fixed` and `slice` are the same memory. `array` is independent from the moment it's created.

# Going the other way

`Array<T>` to `Slice<T>` hands out the array's backing `[]T` without copying:

```haxe
var array: Array<Int> = [1, 2, 3];
var slice: Slice<Int> = array;

slice[0] = 100;
trace(array[0]);   // 100

array.push(4);     // may reallocate the backing slice
slice[0] = 200;
trace(array[0]);   // 100 or 200, depending on capacity
```

Once the array grows past its capacity it gets a new backing slice, and the old `Slice` is detached. Don't rely on either outcome. Treat a slice taken from an array as valid only until the array is next modified in length.

If the array is a view (see below) whose source doesn't have the exact element type, the conversion copies instead.

# Array casts and views

Casting between `Array` types with different element types, for example `Array<Child>` to `Array<Parent>` or `Array<T>` to `Array<Dynamic>`, doesn't copy. It wraps the original in an `HxArrayView`, so reads and writes go through to the source array.

# Rules of thumb

- `Slice to Array` is always a copy. Mutating the array never affects the slice or the Go value it came from.
- `Array to Slice` is cheap and shared. It's fine for passing to Go APIs immediately, but not for holding onto across `push`, `insert` or `resize`.
- If you need shared mutable state with Go code, keep it as a `Slice<T>` (or `GoArray`) end to end.
- `Slice<T>.append` returns the new slice, as in Go: `s = s.append(v)`.
- `GoArray` is a value type. Assigning one `GoArray` to another copies it. Converting it to a `Slice` does not.