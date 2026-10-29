# Using Go Structs

Externs let you use Go structs that are already defined in Go (see [[Externs]]). This page covers the other direction: defining struct-like types in Haxe.

## Background: classes are pointers
A Haxe class compiles to a Go struct, but you only ever handle it through a pointer (`*Hx_Obj_vector2`). It also carries a `VTable` field, an interface that every method call goes through. That gives Haxe's reference semantics and inheritance, at a cost:

- `new` usually allocates on the heap.
- Every method call is an indirect interface call that Go can't optimise as easily.
- An `Array<Vector2>` is an array of pointers, so iterating it does a pointer dereference per element.

For small data types (vectors, colours, vertices, keys), you often want a plain value instead. hx2go has two tools for that.

## `go.Value<T>`

`go.Value<T>` stores a class **by value** instead of by pointer. It works with any Haxe class.

```haxe
class Vector2 {

    public var x: Float;
    public var y: Float;

    public function new(x: Float = 0, y: Float = 0) {
        this.x = x;
        this.y = y;
    }

}

function main() {
    var a: go.Value<Vector2> = new Vector2(5, 10);
    a.x = 15;                       // a = (15, 10)

    var b: go.Value<Vector2> = a;   // value -> value: copied
    b.y = 20;                       // b = (15, 20), a unchanged

    var c: Vector2 = a;             // value -> reference: copied into a new object
    c.x = 25;                       // c = (25, 10), a unchanged

    var d: Vector2 = c;             // reference -> reference: shared, as usual
    c.y = 35;                       // c and d = (25, 35)

    trace(a);   // (15, 10)
    trace(b);   // (15, 20)
    trace(c);   // (25, 35)
    trace(d);   // (25, 35)
}
```

### Semantics

| Assignment | Effect |
| --- | --- |
| `Value<T>` to `Value<T>` | Copy |
| `T` to `Value<T>` | Copy |
| `Value<T>` to `T` | Copy into a new heap object |
| `T` to `T` | Shared reference (normal Haxe) |

So any time a value crosses into or out of `go.Value`, it's copied. Only plain class references share.

That means passing a `Value<T>` to a function that takes a `T` hands it a **copy**. Changes the function makes won't be visible to the caller. Take a `go.Value<T>` parameter if you want to make the copy explicit, or pass a plain `T` if you want sharing.

### When to use it

`go.Value<T>` is a good fit for:

- small, immutable-ish data: vectors, colours, rectangles, keys
- locals in hot loops, which avoid a heap allocation per `new`
- packed storage: a `go.Slice<go.Value<Vertex>>` is one contiguous block of memory instead of a slice of pointers

It's a poor fit for:

- objects with identity: anything you compare with `==`, store in an `ObjectMap`, or share between owners
- large classes that get passed around a lot, since every copy copies every field

## `@:go.Static`

> 🚧 **Pending implementation.** The behaviour described here may change and is not present just yet.

`@:go.Static` removes the vtable from a class. Method calls become direct, static calls, and the struct no longer carries a `VTable` field.

```haxe
@:go.Static
class Vertex {

    public var x: Float;
    public var y: Float;
    public var z: Float;

    public function new(x: Float, y: Float, z: Float) {
        this.x = x;
        this.y = y;
        this.z = z;
    }

    public function length(): Float {
        return Math.sqrt(x * x + y * y + z * z);
    }

}
```

With no vtable, there's nothing to dispatch on, so a `@:go.Static` class:

- **can't be extended**, and its methods can't be overridden
- **can't implement interfaces**, since Haxe interfaces are built on the vtable

The `VTable` field is gone, so the struct holds exactly its own fields. That makes it a good fit for structured data such as vertices, particles and network messages.

## Combining them

The two are designed to be used together. `go.Value<T>` of a `@:go.Static` class gives the closest thing to a plain Go struct: copied by value, contiguous in slices, statically dispatched, with no hidden fields.