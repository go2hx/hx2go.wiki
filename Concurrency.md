hx2go supports two concurrency models, and you can mix them freely:

- **Go-style** (`go.Chan`, `go.Syntax.go`, `select`, `defer`) maps one-to-one onto Go. Use this for new code.
- **Haxe-style** (`sys.thread.*`, `haxe.atomic.AtomicInt`) is the portable Haxe API, implemented on top of goroutines and channels. Use it for cross-target code and existing libraries.

# Goroutines
`Syntax.go` runs a closure as a goroutine. Locals are captured as normal.

```haxe
import go.Syntax;

Syntax.go(() -> trace('in a goroutine'));
Syntax.go(worker.bind(ch, 10));
```

Like Go, the program exits when `main` returns. Running goroutines are not waited for.

# Channels

```haxe
import go.Chan;

var ch: Chan<Int> = new Chan();       // unbuffered
var buf: Chan<Int> = new Chan(16);    // buffered, capacity 16

ch.send(1);                           // ch <- 1
var v = ch.receive();                 // <-ch

var r = ch.tryReceive();              // v, ok := <-ch
if (!r.ok) trace('closed');
```

For directional parameters, use `go.SendChan<T>` (`chan<- T`) and `go.ReceiveChan<T>` (`<-chan T`).

## Example

```haxe
import go.Chan;
import go.Syntax;

function sum(c: Chan<Int>, values: Array<Int>): Void {
    var total = 0;
    for (v in values) total += v;
    c.send(total);
}

function main() {
    var arr = [7, 2, 8, -9, 4, 0];
    var ch: Chan<Int> = new Chan();

    Syntax.go(sum.bind(ch, arr.slice(0, 3)));
    Syntax.go(sum.bind(ch, arr.slice(3, 6)));

    var x = ch.receive();
    var y = ch.receive();
    trace(x, y, x + y);
}
```

# Select

`Syntax.select` takes cases built with `Select.receive`, `Select.send` and `Select.defaultCase`:

```haxe
import go.Syntax;

Syntax.select(
    Select.receive(ch, v -> trace(v)),               // case v := <-ch:
    Select.send(out, 1, () -> trace('sent')),        // case out <- 1:
    Select.defaultCase(() -> trace('nothing ready')) // default:
);
```

Name the receive parameter `_` to discard the value.

## Example: fibonacci

```haxe
import go.Syntax;
import go.Chan;

function fib(c: Chan<Int>, quit: Chan<Int>): Void {
    var x = 0;
    var y = 1;
    var f = true;

    while (f) {
        Syntax.select(
            Select.send(c, x, () -> {
                var v = x;
                x = y;
                y = v + y;
            }),
            Select.receive(quit, _ -> f = false)
        );
    }
}

function main() {
    var c: Chan<Int> = new Chan();
    var quit: Chan<Int> = new Chan();

    Syntax.go(() -> {
        for (i in 0...10) trace(c.receive());
        quit.send(0);
    });

    fib(c, quit);
}
```

# Defer

```haxe
Syntax.defer(() -> trace('second'));
trace('first');
```

The body runs when the enclosing function returns, including when it unwinds from a throw. The closure can contain any number of statements.

# Go's sync package
The Go standard library is available through externs, so `go.sync.Mutex`, `go.sync.WaitGroup`, `go.sync.atomic.*`, etc work directly:

```haxe
import go.Syntax;
import go.sync.WaitGroup;

function main() {
    var wg: WaitGroup = {};

    for (i in 0...4) {
        wg.add(1);
        Syntax.go(() -> {
            Syntax.defer(() -> wg.done());
            Sys.sleep(i);
        });
    }

    trace('enter');
    wg.wait();
    trace('exit');
}
```

# Haxe threading

The standard `sys.thread` API is supported:

| API | Supported |
| --- | --- |
| `Thread.create`, `Thread.current`, `Thread.main` | ✅ |
| `sendMessage` / `Thread.readMessage` | ✅ |
| Thread callbacks (`onCreate`, `onStart`, `onJobDone`, `onAbort`, `onExit`) | ✅ |
| `Mutex` (re-entrant) | ✅ |
| `Lock`, `Semaphore`, `Condition`, `Deque` | ✅ |
| `Tls<T>` | ✅ |
| `haxe.atomic.AtomicInt` | ✅ |
| `haxe.EventLoop` (main loop) | ✅ |
| Thread names | ✅ |

```haxe
import sys.thread.Thread;
import sys.thread.Lock;

function main() {
    var done = new Lock();

    Thread.create(() -> {
        var msg: String = Thread.readMessage(true);
        trace('got $msg');
        done.release();
    }).sendMessage('hello');

    done.wait();
}
```

## How it works internally

All of this lives in `_std/sys/thread` and `_std/haxe/atomic`, written in Haxe on top of the `go.*` APIs.

**Threads are goroutines.** `ThreadImpl.create(job)` is `Syntax.go(job)`. There is no OS thread per Haxe thread.

**Thread identity comes from the goroutine ID.** Go doesn't expose goroutine IDs, so `ThreadImpl.getGoroutineId()` reads it from the header of `runtime.Stack(buf, false)` (`goroutine 42 [running]: …`). Everything that needs to know "which thread am I" is built on this, including `Tls`, `Mutex` re-entrancy and `Thread.current()`.

**Event loop.** If `haxe.EventLoop` is used anywhere, the generated `main` runs the main thread's loop after your `main()` returns, so timers and events fire as on other targets.

## Good to know

- **Goroutine ID lookup isn't free.** Each call captures a stack header and parses it. `Tls` access, `Mutex.acquire`/`release` and `Thread.current()` all pay this cost. Avoid `Tls` and `sys.thread.Mutex` in hot loops, and prefer `go.sync.Mutex` or channels there.
- **Goroutines from `Syntax.go` aren't registered threads.** Calling `Thread.current()` inside one returns a native thread (`isNative == true`) with no event loop. Call `disposeNative()` before the goroutine exits, or use `Thread.create` instead.
- **The process doesn't wait for threads.** Join explicitly with a `Lock`, a channel or a `WaitGroup`.