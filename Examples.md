# Examples
 
All examples are in [`examples/`](https://github.com/go2hx/hx2go/tree/main/examples). Run them from the root of the repository:
 
```sh
haxe examples/asciigraph/build.hxml
```
 
The first run also downloads the Go libraries and generates their externs, so it takes longer. New to hx2go? Start with [asciigraph](#asciigraph).
 
## Overview
 
| Example | Domain | What it is | Built with |
| --- | --- | --- | --- |
| [http_fileserver](#http_fileserver) | Infrastructure | HTTP file server | Go standard library |
| [tsnet](#tsnet) | Infrastructure | Private web service on a Tailscale network | tsnet |
| [ssh_client](#ssh_client) | Infrastructure | Graphical SSH client | Fyne, x/crypto/ssh |
| [gorm](#gorm) | Databases | SQLite storage through an ORM | GORM |
| [asciigraph](#asciigraph) | Command line | Line graph as text | asciigraph |
| [bubbletea](#bubbletea) | Command line | Interactive terminal app | Bubble Tea |
| [gtk](#gtk) | Desktop | GTK 4 window | gotk4 |
| [miqt](#miqt) | Desktop | Qt click counter | MIQT |
| [go-app](#go-app) | Web | Browser app and its server | go-app |
| [wisdom](#wisdom) | Web | HTML rendering without a browser | wisdom (Haxe) |
| [ebiten](#ebiten) | Games | Minimal game loop | Ebitengine |
| [audio-visualiser](#audio-visualiser) | Audio and graphics | Music player with a live spectrum | raylib, go-dsp |
| [goja](#goja) | Scripting | Embedded JavaScript | goja |
| [go_lua](#go_lua) | Scripting | Embedded Lua | go-lua |
| [hscript](#hscript) | Scripting | Embedded Haxe-like scripts | hscript (Haxe) |
| [wasm](#wasm) | Plugins | WebAssembly plugin and host | wazero |
| [embed](#embed) | Integration | Haxe package used from a Go program | Go standard library |
| [ollama](#ollama) | AI | Chat with a local language model | Ollama |
| [bluetooth](#bluetooth) | Hardware | Bluetooth device scanner | TinyGo Bluetooth |
| [simd](#simd) | Performance | SIMD benchmark | Go standard library |
 
For complete projects, see [Made with hx2go](#made-with-hx2go).
 
# Infrastructure
 
## http_fileserver
 
Serves a folder over HTTP at `http://localhost:8082`. It only uses `go.net.Http`, so there is no `-D go-lib` in its `build.hxml`.
 
The served folder is the one the program runs in. With the included `build.hxml` that is the generated Go module, so you will see the generated code. Change `dir` in `Main.hx` to serve something else.
 
**Use it for:** web servers, internal tools, sharing files on a local network.
 
<img width="700" alt="File listing in the browser" src="https://github.com/user-attachments/assets/fa733391-33f4-4462-9793-318ce707a8ce" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/http_fileserver)
 
## tsnet
 
Joins your Tailscale network as its own device, named `hx2go`, and serves a web page there. The page greets each visitor with their Tailscale name and the device they are connecting from.
 
The program looks up who is visiting through Tailscale itself, so it needs no login page or password storage.
 
**Use it for:** private dashboards, admin panels and internal services.
 
**Setup:** a Tailscale account. Follow the login link printed on the first run, then open `http://hx2go/` from a device on the same network.
 
<img width="450" alt="tsnet example greeting a visitor" src="https://github.com/user-attachments/assets/737d9b66-3ec8-461f-8fa9-2b20b73dddc2" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/tsnet)
 
## ssh_client
 
A desktop SSH client. Fill in a host, user and password, and it opens a remote shell in an embedded terminal.
 
This is the largest example that uses Go libraries. It combines six Go packages and shows a goroutine that updates the interface, plus a Haxe class (`FixEscapes`) that acts as a Go `io.WriteCloser` through `@:go.Export`.
 
**Use it for:** remote administration, server tooling, or as a starting point for a larger desktop app.
 
**Setup:** a desktop session, a C compiler and the graphics development packages for your OS.
 
> **Warning:** this example does not verify host keys (`insecureIgnoreHostKey`). Replace that before connecting over a network you don't trust.
 
<img width="700" alt="SSH client window" src="https://github.com/user-attachments/assets/0da01a97-17ab-4a3c-9ce5-51780cbdab77" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/ssh_client)
 
# Databases
 
## gorm
 
Creates a SQLite database, then adds, finds, updates and deletes a product. It prints nothing by itself, the result is in `test.db`.
 
The model is a normal Haxe class. `@:go.Tag` adds the Go struct tag GORM needs to embed its base model:
 
```haxe
@:go.Tag('gorm:"embedded"')
public var model:Model;
```
 
Columns get the generated Go field name, so in queries `code` is `hx_field_code`.
 
**Use it for:** backends, and apps that store structured data.
 
**Setup:** a C compiler, for the SQLite driver.
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/gorm)
 
# Command line
 
## asciigraph
 
Draws a list of numbers as a line graph in the terminal. It is six lines long, which makes it the easiest way to see how `-D go-lib` works: add the package, import it, call it.
 
```
 10.00 ┤        ╭╮
  9.00 ┤ ╭╮     ││
  8.00 ┤ ││   ╭╮││
  7.00 ┤ ││   ││││╭╮
  6.00 ┤ │╰╮  ││││││ ╭
  5.00 ┤ │ │ ╭╯╰╯│││╭╯
  4.00 ┤╭╯ │╭╯   ││││
  3.00 ┼╯  ││    ││││
  2.00 ┤   ╰╯    ╰╯╰╯
```
 
**Use it for:** command line output and quick monitoring scripts.
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/asciigraph)
 
## bubbletea
 
A countdown that updates in place and responds to the keyboard. Press `q` or `ctrl+c` to quit early.
 
The Haxe `Model` class implements Bubble Tea's Go interface with `@:go.Export`, and handles incoming messages with `Syntax.typeSwitch`. See [[Implementing Go Interfaces]] for how that works.
 
**Use it for:** interactive terminal apps, setup wizards and installers.
 
<img width="700" alt="Bubble Tea countdown in a terminal" src="https://github.com/user-attachments/assets/6a8519dc-c41e-4444-911c-7cf21ed63113" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/bubbletea)
 
# Desktop
 
## gtk
 
Opens a GTK 4 window containing a label. It shows the basic structure of a GTK app: create the application, then build the window when it activates.
 
**Use it for:** Linux desktop apps, especially for GNOME.
 
**Setup:** a C compiler and the GTK 4 development packages.
 
<img width="700" alt="GTK 4 window with a label" src="https://github.com/user-attachments/assets/bd71b1bd-b0c4-4c72-9030-fb53a80ab6ca" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/gtk)
 
## miqt
 
A Qt button that counts how often you click it. The click handler is a normal Haxe closure that updates a local variable.
 
**Use it for:** desktop apps that run on Windows, macOS and Linux.
 
**Setup:** a C++ compiler and the Qt development packages.
 
<img width="300" alt="Qt button that counts clicks" src="https://github.com/user-attachments/assets/3d004734-59c2-47b6-8a25-b0d0395a1e31" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/miqt)
 
# Web
 
## go-app
 
A page with a text field that greets you as you type. It is served at `http://localhost:8080`.
 
The same Haxe code is built twice: once as WebAssembly for the browser, and once as the server that delivers it. `Build.hx` runs both builds.
 
**Use it for:** web apps where the client and server share code.
 
<img width="300" alt="go-app greeting page" src="https://github.com/user-attachments/assets/16c258f1-5c1b-4736-bfb3-8daea46b143c" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/go-app)
 
## wisdom
 
Renders HTML markup with wisdom, a virtual DOM library written in Haxe. There is no browser involved: a custom backend writes the result to Haxe's `Xml` type.
 
It uses no Go libraries, and shows that an existing Haxe library can run on the Go target.
 
**Use it for:** server-side rendering and generating HTML.
 
**Setup:** `haxelib git wisdom https://github.com/jeremyfa/wisdom`
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/wisdom)
 
# Games, graphics and audio
 
## ebiten
 
Opens a window, draws "Hello, World!" and closes after about five seconds. The `Game` class has the three methods every Ebitengine game needs: `update`, `draw` and `layout`.
 
**Use it for:** 2D games.
 
**Setup:** a desktop session. Depending on your OS, also a C compiler and the graphics development packages.
 
<img width="500" alt="Ebitengine window" src="https://github.com/user-attachments/assets/37e77437-e751-46bf-ae56-7d2e636e673c" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/ebiten)
 
## audio-visualiser
 
Drop an audio file on the window to play it and see its frequencies as moving bars.
 
raylib handles the window, drawing and audio, and go-dsp calculates the spectrum. The Haxe function `onAudio` is passed directly to raylib, which calls it with the audio samples as they play.
 
**Use it for:** audio tools, visualisations and creative coding.
 
**Setup:** a desktop session. Depending on your OS, also a C compiler and the graphics and audio development packages.
 
<img width="700" alt="Audio spectrum bars" src="https://github.com/user-attachments/assets/0bc075e7-f5f7-4047-b6ef-0287b33211cf" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/audio-visualiser)
 
# Scripting and plugins
 
## goja
 
Runs JavaScript inside a Haxe program. The script calls a Haxe function (`log`), and Haxe calls a JavaScript function (`greet`) as if it were a normal `String->String`.
 
**Use it for:** user scripts, automation rules and configurable behaviour.
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/goja)
 
## go_lua
 
Starts a Lua interpreter, loads its standard libraries and runs one line of Lua.
 
**Use it for:** game modding and configuration scripts.
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/go_lua)
 
## hscript
 
Runs a script written in Haxe syntax while the program is running. The script receives `Math` and an array of angles from the host program, and returns the sum of their cosines.
 
Like wisdom, this uses an existing Haxe library and no Go libraries.
 
**Use it for:** modding and scripting, when script authors already know Haxe.
 
**Setup:** `haxelib git hscript https://github.com/HaxeFoundation/hscript`
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/hscript)
 
## wasm
 
Two Haxe programs: a plugin compiled to WebAssembly, and a native host that loads and runs it. The plugin calls a function in the host, which calls back into the plugin.
 
```
Host.hx:21: host: square(21) = 441
Client.hx:10: client: double(21) = 42
```
 
See [[WASM]] for a full walkthrough.
 
**Use it for:** plugin systems where plugins should not get full access to the machine.
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/wasm)
 
# Integration

## embed

A Go program that imports a shopping cart written in Haxe. This is the reverse of the other examples: here `main.go` is in charge and calls the Haxe code.

The Haxe class is compiled to a Go package with `-D go-package` and `-D go-no-entry`. Its methods get normal Go names through `@:go.Export`, and invalid input comes back as a regular Go `error`.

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
```
total: 117
John pays 117
error: Invalid quantity!
```

See [[Calling Haxe from Go]] for a full walkthrough.

**Use it for:** adding Haxe to an existing Go project.

[Source](https://github.com/go2hx/hx2go/tree/main/examples/embed)

# AI
 
## ollama
 
A terminal chat with a language model running on your own computer. The reply is printed as it is generated. Each message is separate, so the model does not remember earlier ones.
 
**Use it for:** local assistants and text processing without a cloud service.
 
**Setup:** [Ollama](https://ollama.com) has to be running. Download the model with `ollama pull gemma3:270m`.
 
<img width="700" alt="Chat with a local model in a terminal" src="https://github.com/user-attachments/assets/34cef6eb-47a8-4636-b920-7539e440279a" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/ollama)
 
# Hardware and performance
 
## bluetooth
 
Scans for nearby Bluetooth devices for ten seconds. It prints the address, name and signal strength of each new device, then the total. A goroutine stops the scan when the time is up.
 
**Use it for:** IoT projects and device discovery.
 
**Setup:** a Bluetooth adapter, and permission for your terminal to use it.
 
<img width="700" alt="Bluetooth scan results in a terminal" src="https://github.com/user-attachments/assets/25d84457-d8b1-4846-bc25-5d3b416d94e7" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/bluetooth)
 
## simd
 
Adds up the same numbers with a normal loop and with SIMD instructions, then prints both times and the speedup. The externs for Go's `simd` package are written by hand, so it is also a short example of [[Externs]].
 
**Use it for:** number crunching, signal processing and other hot loops.
 
**Setup:** set the environment variable `GOEXPERIMENT=simd`. SIMD may be emulated on some platforms, such as Apple silicon, so the speedup varies.
 
<img width="700" alt="SIMD benchmark timings" src="https://github.com/user-attachments/assets/27ab849c-a2bd-43de-a2ab-577225a9df51" />
 
[Source](https://github.com/go2hx/hx2go/tree/main/examples/simd)
 
# Made with hx2go
 
Complete projects outside this repository.
 
## Horse Clanker
 
A short 3D jousting game that runs in the browser. You play a horse, steer your lance with the mouse and hold your own against other horses. PXshadow and MKI made it for the HaxeJam 2026 Summer Jam, using Ebitengine and Tetra3D.
 
**Shows:** a complete 3D game in Haxe, running on Go game libraries and playable on the web.
 
<img width="700" alt="Horse Clanker gameplay" src="https://github.com/user-attachments/assets/fb938268-4870-4c86-9f54-69d74bbb495c" />
 
[Play it on itch.io](https://pxshadow.itch.io/horse-clanker) (the source code is a download on the same page)
 
## mki.sh
 
MKI's personal blog, with posts about programming. Built with net/http, gorm, goadmin and goldmark.
 
**Shows:** hx2go used for a real, public website.
 
<img width="700" alt="mki.sh screenshot 1" src="https://github.com/user-attachments/assets/01b871d1-f945-4388-9fc7-dce2e064f30d" />
 
<img width="700" alt="mki.sh screenshot 2" src="https://github.com/user-attachments/assets/ea03a731-ec78-4c39-bc0d-d85090d30642" />
 
 
[Visit mki.sh](https://mki.sh)
