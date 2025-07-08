Welcome to Part 0 of the Tutorial!

This section is all about setting up our project so that we can start making progress in Part 1 on the actual game.

## Assumptions
My focus here is on building the project using the following constraints:
* Written in Go
* Using Raylib 5.5 (via the Go bindings)
* Written for Desktop _and_ Web from the start

However, my intention is _not_ to provide a guide on how to write in Go or how to make a game in Raylib. There will certainly be points where I dive into a bit more detail explaining things, but this is a more focused tutorial. As such, having at least some knowledge of both Go and Raylib will be helpful in following along.

## Getting Started - Installation
There will be a few things that we need to do in order to set up. The first thing is to install Go in your development platform of choice. I'll be developing on an Ubuntu VM using WSL - as far as I know, there shouldn't be many major differences if you're developing on Mac or Windows natively. You can find installation instructions for all three platforms at https://go.dev/doc/install .

Once Go is installed, we'll want to create a new directory - I'll be calling mine `dungeons-of-go`. This will serve as the root directory for the project.

Next, we'll want to create a new module which will house all of our files and assets. Run the following within your project directory:

`go mod init app`

This should create a `go.mod` file in the directory that (right now) looks very basic:

```
module app

go 1.24.4
```

Next, create a folder within the project directory called `assets`. With this folder created, you should have the following project structure:
```
+ dungeons-of-go
  + assets
  - go.mod
```

With the assets folder created, you'll next want to provide an image to store _in_ the assets folder. I'll be using https://dwarffortresswiki.org/Tileset_repository#16x16-RogueYun-AgmEdit.png . Download the image and put it in the assets folder. For most (possibly all) of the tutorial, this is the only asset we'll need. However, we want to keep the assets in a distinct folder to more easily embed them (necessary for web builds), and to keep our project structure tidy.

After we've installed the asset, we next want to clone the raylib-wasm bindings. Using the instructions from https://github.com/BrownNPC/Raylib-Go-Wasm, we're going to do the following:
1. Run `git clone https://github.com/BrownNPC/Raylib-Go-Wasm.git` from the root project directory. This should create a folder at the same level as go.mod and assets, called `Raylib-Go-Wasm`.
2. Run `cp "$(go env GOROOT)/lib/wasm/wasm_exec.js" ./Raylib-Go-Wasm/index/wasm_exec.js` - this only needs to be done once, so we're doing it now so we don't need to worry about it later
3. Run `go build ./Raylib-Go-Wasm/server/server.go` - this will build the server application. We should only need to build this once, since all the game logic will be in a separate application; this means we'll be able to rerun the server after we've rebuilt the app, without needing to rebuild the server
4. **[Optional]** You'll want to update the `.gitignore` file if you're storing this in a git repository. Open up the `.gitignore` file, and down at the bottom add the following:

```
# App-specific files
Raylib-Go-Wasm/
server
app
```

This will prevent you from uploading a cloned copy of the raylib wasm library, as well as the binaries for the server and application. If you're following along with the various branches I'll be building, this will be why you won't see the Raylib-Go-Wasm folder on git - following the steps here, however, will let you build the application without a problem.

## Creating a 'Hello World' app 
The final part here is a bit "forward looking". In order to make sure we've set everything up correctly, we want to have a very basic raylib app that we can build for both desktop and web. We're also going to create a make file so we can easily manage building desktop and web builds from one place - the instructions in the raylib wasm repo highlight the changes that need to be made, but I'd prefer to have a script make these changes for us.

### Creating the main application
Create a file `main.go`, and put the following in the file:

```
package main

import rl "github.com/gen2brain/raylib-go/raylib"

func main() {
	rl.InitWindow(800, 600, "Hello World")
	rl.InitAudioDevice()
	rl.SetTargetFPS(60)

	game := initGame()

	game.run()

	game.unloadGame()

	rl.CloseAudioDevice()
	rl.CloseWindow()
}
```

When you save this, there will be two things that immediately get flagged:
1. The import statement - this is an easy fix, we just need to include the package! Run the following in the command line (or your IDE might offer a way to manage this automatically - VS Code does, at least, with the Golang extensions): `go get github.com/gen2brain/raylib-go/raylib`
2. A reference to a function `initGame()` that doesn't exist - this is because we haven't written it yet!

Create a second file, `game.go`, and put the following in the file:

```
package main

type Game struct {
}

func initGame() Game {
	return Game{}
}

func (g *Game) unloadGame() {
}

func (g *Game) render() {}

func (g *Game) update() {}

func (g *Game) handleInput() {}
```

This defines a skeleton game structure, an init method to create a new game struct instance to pass around, as well as some functions we'll want to call against an instance of the Game struct. They're empty at the moment, but don't worry - we'll fill them in later. You'll notice, though, that there isn't a run function. This will be defined separately - the reason for this is because Go allows us to optionally compile files based on build tags. We want to change how we'll run the game based on whether it's a desktop or web build. It's not the most elegant solution, but it's workable and allows us to build both types of applications with minimal fuss.

So let's create two more files - first, create `desktoploop.go` and put the following in:
```
//go:build !web

package main

import rl "github.com/gen2brain/raylib-go/raylib"

func (game *Game) run() {
	for !rl.WindowShouldClose() {
		game.handleInput()
		game.update()
		game.render()
	}
}
```

If you've used raylib before, this should look very familiar to you - we open up a loop and as long as the window shouldn't close, we keep running that loop. The top line, `//go:build !web`, is so that as long as the build tag `web` is _not_ defined, we'll use this as our main loop. Since we only really care about a different run loop for web builds, I opted to include this in all other cases. This also makes intellisense happy, as by default (at least in VS Code) build tags aren't defined by default.

Now, create `webloop.go`, and put the following in:
```
//go:build web

package main

import rl "github.com/gen2brain/raylib-go/raylib"

func (game *Game) run() {
	var update = func() {
		game.handleInput()
		game.update()
		game.render()
	}

	rl.SetMainLoop(update)

	for !rl.WindowShouldClose() {
		update()
	}
}
```

This creates a slightly different run function, using the guidance from https://github.com/BrownNPC/Raylib-Go-Wasm - we need to define our runloop in an update function, and then set the main loop using that update function. This `SetMainLoop` call is specific to the Wasm bindings library - Raylib normally doesn't have this. With the main loop set, we'll continue to loop through it until the main window should close. You'll also notice that we've included the build tag directive at the top - this file will only compile when the build tag `web` is provided. This makes this file and `dekstoploop.go` mutually exclusive - we define a singular run function for the game struct, either for the desktop build _or_ the web build.

Now, to test our application, return to `game.go`. In the function `render`, include the following:
```
...
func (g *Game) render() {
	rl.BeginDrawing()
	rl.ClearBackground(rl.RayWhite)
	rl.DrawText("Hello, World!", 20, 20, 20, rl.Blue)
	rl.EndDrawing()
}
...
```

This will render a simple "Hello, World!" string in blue against a white background in the top left corner (in Raylib, the coordinate system is based in the top left corner - so Y=0 is at the top of screen, and as Y increases you move down the screen). Compile this with `go build` in the command line, and once built run the app (either with `./app` or `./app.exe` - from here on out, I'll be using `./app` since I'm developing on Linux). You should see a small white screen with blue text - if you do, it means that raylib was installed correctly, the build worked as expected (using the desktop loop), and we have a (very simple) application!

### Building the app for web
Now that we have an app running, let's also build it for web. Thankfully, _most_ of the work is done for us already! We've already made a distinct run loop that works with Raylib Go Wasm, we've installed and built the locally cloned copy and server - all that's left to do is update the go.mod file. However, in my experience doing this update causes all sorts of weirdness with your IDE and you need to keep commenting/uncommenting files. So instead, I'll be building a make file that will allow us to swap out versions of a go.mod file based on the type of build we want to make!

First, copy `go.mod` and create two versions - `desktopgo.mod` and `webgo.mod`.

Next, for `webgo.mod`, add the following line at the end of the file:
```
replace github.com/gen2brain/raylib-go/raylib => ./Raylib-Go-Wasm/raylib
```

After making this change, create a file `Makefile` and add the following content. **Note**This file is tested to work for unix-based systems. On Windows 11, using the terminal, `rm` and `cp` _should_ work as well. Assuming you have support for Make on your windows machine, this makefile _should_ run as-is. However, if it doesn't, you'll need to do some tinkering if you want to automate these steps:
```
setup-desktop:
	rm -f go.mod && cp desktopgo.mod go.mod
	go mod tidy

setup-web:
	rm -f go.mod && cp webgo.mod go.mod
	go mod tidy

build:
	make setup-desktop
	GOOS=linux GOARCH=amd64 go build

build-web:
	make setup-web
	GOOS=js GOARCH=wasm go build -tags web -o ./Raylib-Go-Wasm/index/main.wasm .
```

This provides us with four actions:
1. setup-desktop - this copies the desktopgo.mod file contents to go.mod, and runs `go mod tidy`. This should get you back into a good local development state
2. setup-web - this copies the webgo.mod file contents to go.mod, and runs `go mod tidy`. This is necessary to get the build ready for web
3. build - this is the basic 'build' command, ensuring the right desktop-supported go.mod file is in place. If you aren't building for linux/amd64, you'll need to update the GOOS and GOARCH args to target your desired architecture
4. build-web - this will set up the web-compliant go.mod file, define the right GOOS and GOARCH commands, leverage the 'web' tag to get the right web loop built, and put the output in Raylib-Go-Wasm/index so that you can run it

Let's try this out! In your root directory, where the Makefile is, delete the App (i.e. `rm app`). Then, run `make build`. Assuming it runs successfully, there should be a new app in place that you can run - it'll still print out "Hello World".

But now let's try making the web build! Run `make build-web` - the first time you run this, you'll likely notice in the output that a new package is being downloaded: github.com/BrownNPC/wasm-ffi-go v1.1.0 . This is a package that's needed for the Wasm build to work as expected. If you open `go.mod` and `webgo.mod`, you'll notice they're different. Copy all the contents of go.mod back to webgo.mod - this will ensure moving forward that we have the right packages in place.

At this point, we can try running the web build. Since we already compiled the server earlier (and remember, the game logic doesn't need to be compiled into the server), you should be able to run the `server` application. You should see a message like `Serving Raylib-Go-Wasm/index on localhost:8080`. Open up localhost:8080, and you'll see the same Hello World screen! We now have a successful web build, we've decoupled the game logic from the build logic, and we can swap back and forth simply by running a couple of make commands! As a bonus, if you want to publish your web builds anywhere (such as itch.io), all you need to do is copy the contents of the `Raylib-Go-Wasm/index` folder and you're all set!

## Wrapping up
With that, we're all set to start making our game! As a cleanup step (so that future commits won't keep flopping back and forth), I'll be adding the following to the bottom of my .gitignore:

```
go.mod
go.sum
```
Since the makefile defines the go.mod file contents automatically, we can still build our application as needed. However, the go.mod file will change based on whether the desktop or web mod files were last copied - to keep the commit history clean, I'll be ignoring the end go.mod file contents. You can also add `assets/` to your .gitignore if you don't want to make your assets available. As I plan on using opensource assets with credit for this project, I'll be leaving the assets folder up.

And we're all done! Commit any changes you have, and get ready to start the actual adventure of building a roguelike in Go!