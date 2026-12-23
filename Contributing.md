# Contributing
 
This page takes you from a fresh clone to a working compiler pass. It assumes you know Haxe. You don't need to know Go well, but being able to read it helps.
 
For larger changes, open an issue first so we can talk about the approach.
 
# Setup
 
You need the Haxe and Go versions listed in the [README](https://github.com/go2hx/hx2go#requirements).
 
```sh
git clone https://github.com/go2hx/hx2go --recursive
cd hx2go
haxelib dev hx2go .
haxelib git utest https://github.com/PXshadow/utest go-target
```
 
Check that everything works before you change anything:
 
```sh
haxe Tests.hxml
```
 
The first run also builds the compiler. The tests use Go's race detector, which may need a C compiler.
 
# How the compiler works
 
```
Haxe code -> HXB archive -> passes -> normaliser -> writers -> gofmt -> Go
```
 
| Step | Where | What it does |
| --- | --- | --- |
| Init | `source/go/Init.hx` | Macro that runs inside Haxe. Reads the defines, has Haxe write an HXB archive, then starts the compiler |
| Context | `source/hx2go/Context.hx` | Loads the archive and drives everything below |
| Passes | `source/hx2go/passes/` | Rewrite Haxe expressions into something Go can express |
| Normaliser | `source/hx2go/normaliser/` | Moves code into temporary variables where Haxe allows something as an expression and Go doesn't |
| Writers | `source/hx2go/writers/` | Turn the result into Go source |
 
Two other folders matter:
 
- `_std/` holds the Haxe standard library for Go, and the `go.*` types.
- `runtime/` holds hand-written Go that is copied into every output.
 
The compiler is written in Haxe and compiled to Go by itself. This is the bootstrapped binary in `output/bootstrap`.
 
# Your first pass
 
A pass is a class with two methods:
 
- `match` decides whether the pass wants an expression.
- `execute` changes that expression in place.
 
As an example, we'll make `s.length == 0` faster for strings. Haxe counts characters while Go counts bytes, so `s.length` has to walk through the whole string:
 
```go
int32(utf8.RuneCountInString(s)) == 0
```
 
To know whether a string is empty, the byte length is enough, and Go knows that immediately.
 
Create `source/hx2go/passes/RewriteStringEmpty.hx`:
 
```haxe
package hx2go.passes;
 
import hxb.Typed.HxbTypedExpr;
import hx2go.util.ExprHelper;
 
class RewriteStringEmpty extends CompilerPass {
 
    public function match(expr: HxbTypedExpr): Bool {
        return switch expr.expr {
            case TBinop(OpEq, { expr: TField(_, FInstance({ name: 'String', pack: [] }, _, { name: 'length' })) }, { expr: TConst(TInt(0)) }): true;
            case _: false;
        }
    }
 
    public function execute(expr: HxbTypedExpr, frame: ContextFrame): Void {
        switch expr.expr {
            case TBinop(_, length = { expr: TField(str, _) }, _): {
                context.desubmitNode(length); // no longer in the tree, so later passes should skip it
                expr.expr = ExprHelper.createUntyped('(len({0}) == 0)', [str]).expr;
            }
 
            case _: null;
        }
    }
 
}
```
 
`createUntyped` inserts raw Go code, with `{0}` replaced by the first parameter.
 
Then register it in `createPasses()` in `Context.hx`, before `RewriteStringLength`:
 
```haxe
new hx2go.passes.RewriteStringEmpty(this),
new hx2go.passes.RewriteStringLength(this),
```
 
Put a small program in `testbed/Main.hx`:
 
```haxe
function main() {
    var s = 'hello';
    trace(s.length == 0);
}
```
 
And run it:
 
```sh
haxe Testbed.hxml -D go-no-bootstrap -D go-no-cache
```
 
`output/testbed/main/Hx_Main.go` now contains:
 
```go
_hx_tmp_1 = (len(s) == 0)
```
 
## Why order matters
 
The order is set by the list in `createPasses()` in `source/hx2go/Context.hx`, where you just registered `RewriteStringEmpty` above `RewriteStringLength`.

For each function, every pass first matches against the original code. After that, the passes execute one by one, from the top of that list to the bottom.
 
This means `s.length` was already queued for `RewriteStringLength` before our pass replaced it. Without `desubmitNode`, that pass would still run on the removed expression and add an import nobody uses, which Go doesn't accept:
 
```
"unicode/utf8" imported and not used
```
 
The opposite is `submitNode`. Call it when your pass creates code that other passes still need to handle. It only reaches the current pass and the ones after it.
 
## Useful helpers
 
| Helper | Use it to |
| --- | --- |
| `ExprHelper.createUntyped(code, params)` | Insert raw Go code |
| `ExprHelper.createCallStatic(...)` | Call a static Haxe function |
| `ExprHelper.createCast(expr, type)` | Cast to another type |
| `ExprCopy.copy(expr)` | Copy an expression. Needed when the new code contains the expression you are replacing |
| `context.defineImport(frame, 'math')` | Add a Go import to the current file |
| `context.submitNode(expr, true)` | Let this pass and later ones handle new code, including everything inside it |
| `context.desubmitNode(expr)` | Remove an expression from the queues |
| `context.resolve(path)` | Look up a type |
 
# Testing your changes
 
## Testbed
 
`testbed/Main.hx` is a scratch file. Running the testbed tells Git to ignore your changes to it, so you can't commit them by accident.
 
**When the compiler is rebuilt.** hx2go normally runs the bootstrapped binary, which is only rebuilt when:

- you pass `-D go-rebuild`
- the repository is on a different Git commit than the one it was built from
- the binary doesn't exist yet

Editing the compiler's source is not enough. Until you commit, a plain `haxe Testbed.hxml` keeps using the old binary, without a warning. Use one of these instead:
 
| Command | When |
| --- | --- |
| `haxe Testbed.hxml -D go-no-bootstrap -D go-no-cache` | While you work. Runs the compiler directly from source |
| `haxe Testbed.hxml -D go-rebuild` | When you're done. Rebuilds the compiler first, which takes longer |
 
## Compare with the release
 
`-D diff` shows what your change does to the generated Go:
 
```sh
haxe Testbed.hxml -D diff
```
 
It compiles `testbed/Main.hx` twice, once with your version of the compiler and once with the latest haxelib release. Both results are kept:
 
- `output/testbed/main/Hx_Main_dev.go` is yours
- `output/testbed/main/Hx_Main.go` is the release
 
Compare them with any diff tool:
 
```sh
diff output/testbed/main/Hx_Main.go output/testbed/main/Hx_Main_dev.go
```
 
For the pass above, the only change in the code is:
 
```diff
-import "unicode/utf8"
-	_hx_tmp_1 = (int32(utf8.RuneCountInString(s)) == 0)
+	_hx_tmp_1 = (len(s) == 0)
```

<img width="900" alt="Generated Go from the release and the dev version compared in a diff tool" src="https://github.com/user-attachments/assets/fc7e99d7-e8d8-45f4-b161-ff1dd47284a0" />
 
This is a quick way to spot side effects, and the output is useful in a pull request. You don't need any extra flags, since `-D diff` already runs your uncommitted code. If `main` is ahead of the release, those changes show up too.
 
It switches your haxelib version of hx2go to the release and back. If it stops halfway, run `haxelib dev hx2go .` to switch back yourself.
 
## Add a regression test
 
Every fix or feature needs a test in `tests/unit`. The testbed can make one for you:
 
```sh
haxe Testbed.hxml -D test=StringEmpty
```
 
This copies `testbed/Main.hx` to `tests/unit/StringEmpty.hx` and replaces `trace` with `assert`. Write each `trace` so it should print `true`:
 
```haxe
trace(empty.length == 0);
trace(!(full.length == 0));
```
 
Tests are picked up automatically, you don't need to register them. Existing tests are never overwritten.
 
## Run the tests
 
```sh
haxe Tests.hxml -D go-rebuild      # on Go, with your changes
haxe Tests-each.hxml --interp      # on Haxe's own interpreter
```
 
The second command checks that your test describes how Haxe really behaves, and not only what hx2go does. It skips tests that import `go.*`.
 
CI also runs the Haxe compiler's own test suite. You can run it locally with `haxe scripts/haxeunit.hxml`.
 
# Reading and debugging Go
 
Generated files are in `<output>/main`, one per Haxe module. `Main.hx` becomes `Hx_Main.go`. Add `-D go-no-sourcemap` to leave out the `//line` comments, which makes the code much easier to read.
 
| Haxe | Go |
| --- | --- |
| Class `Foo` | `Hx_Obj_foo` |
| Field or method `bar` | `Hx_Field_bar` |
| Static `Foo.bar` | `Hx_Field_foo_bar` |
| Temporary variable | `_hx_tmp_0`, `_hx_tmp_1`, ... |
 
You will see many lines like `_ = name`. Go doesn't allow unused variables, and this counts as using them.
 
When something is wrong, first find out which kind of problem it is:
 
- **Go reports an error.** The generated code is invalid. Open the file and compare that line with your Haxe code. Usually a pass is missing or didn't match.
- **It runs, but the result is wrong.** Make the Haxe code as small as possible, then follow the values through the temporary variables.
- **hx2go itself crashes.** Run it with `-D go-no-bootstrap`, so the error points to the compiler's Haxe source.
 
To see which expressions a pass receives, call this inside `match`. It prints every expression that contains the text, with its type:
 
```haxe
ExprHelper.debug(expr, 'length');
```
 
To step through the code with a debugger, see [[Debugging & Profiling]].
 
# Study: Slice<T>
 
Not everything needs a pass. `go.Slice` in `_std/go/Slice.hx` is almost entirely normal Haxe: an abstract whose methods insert Go code.
 
```haxe
@:pure public inline extern overload function slice(low: GoInt): Slice<T> {
    return Syntax.code("{0}[{1}:]", (this : Slice<T>), (low : GoInt));
}
```
 
This Haxe code:
 
```haxe
var s = new Slice<Int>(2);
s[0] = 5;
s = s.append(7);
```
 
becomes this Go code, shortened:
 
```go
s = make([]int32, 2) // simplified
s[0] = 5
s = append(s, 7)
```
 
Only creating a slice needs help from the compiler, because `make([]int32, ...)` has to know the Go name of the type. `RewriteGoBuiltinCreation` takes care of that, for `Slice`, `Chan` and `Map`.
 
**What to take from this:** try `Syntax.code` in `_std` first. Write a pass when you need type information or have to change how the code is structured.
 
# Study: Syntax.go(...)
 
`Syntax.go` starts a goroutine. It is declared as an `extern` without a body, so a pass has to replace it. `RewriteSyntaxGo` matches the call:
 
```haxe
case TCall({ expr: TField(_, FStatic({ name: 'Syntax', pack: ['go'] }, { name: 'go' })) }, _): true;
```
 
It then builds a call to the function you passed in, and puts `go` in front of it:
 
```haxe
var o = ExprHelper.createUntyped('go {0}', [
    new HxbTypedExpr(TCall(ExprCopy.copy(params[0]), []), params[0].t, expr.pos)
]);
```
 
The result:
 
```go
go func() {
	Hx_Field_sys_println(name)
}()
```
 
**What to take from this:** match on the exact type and field, not only on the name. Here `pack: ['go']` makes sure a user's own `Syntax` class is left alone.
 
# Protips
 
- **Start from an existing pass.** `RewriteSyntaxGo` and `FloatMod` are short and complete.
- **Keep `match` cheap.** It runs on every expression in the program. Do the expensive checks in `execute`.
- **Test more than the simple case.** Many bugs only appear with `Dynamic`, `Null<T>`, generics or side effects, such as `a[i++] += 1`.
- **Don't edit generated Go to fix something.** It's fine for trying out an idea, but the next build overwrites it.
- **Measure slow builds.** `-D go-times` shows the time per pass.
- **See all flags** in [[Defines]].
 
# Before you open a pull request
 
- [ ] There is a test in `tests/unit` that fails without your change
- [ ] `haxe Tests.hxml -D go-rebuild` passes
- [ ] `haxe Tests-each.hxml --interp` passes
- [ ] The pull request says what was wrong or missing. If the generated Go changed, include the output of `-D diff`