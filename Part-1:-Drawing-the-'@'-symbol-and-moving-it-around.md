Welcome to Part 1! In the previous section of this tutorial, we set up a very basic "Hello World" application that printed, well .... "Hello, World!" to the screen. We also set up a bare-bones build system that allowed us to decouple changes needed for building desktop/web from the core gameplay logic. We'll be using that as the foundation for this section of the tutorial.

## Drawing an image to the screen
The first thing we'll need to do is load in the asset we need to draw the '@' symbol (and everything else, for that matter). To accomplish this, we'll load the sprite sheet in our `assets` folder into the game object. The game object will be accessible to pretty much everything we'll be writing - I don't know that this is the most optimized approach to game design, but it will allow us to maintain global state within the game instance fairly easily.

In `game.go`, make the following changes:
```diff
 type Game struct {
+       spritesheet rl.Texture2D
 }
 
 func initGame() Game {
-       return Game{}
+       return Game{
+               spritesheet: rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
+       }
 }
 
 func (g *Game) unloadGame() {
+       rl.UnloadTexture(g.spritesheet)
 }
```

This will load our spritesheet into memory, and store it in a new field in the Game struct called **spritesheet**. We also ensure that, when `unloadGame` is called, we unload the spritesheet. If you followed along from part 0, we are already calling this function after we've moved past the `run` function, meaning we're all set with both the desktop and web builds for loading and unloading the texture.

Speaking of the web build, there's one additional thing we need to do in order to set the textures up for the web. Since this is only necessary for the web build (deploying assets with the executable for desktop builds is a different matter - one we won't get in to here), let's put this code in `webloop.go`:

```diff
 package main
 
-import rl "github.com/gen2brain/raylib-go/raylib"
+import (
+       "embed"
+
+       rl "github.com/gen2brain/raylib-go/raylib"
+)
+
+//go:embed assets
+var ASSETS embed.FS
+
+func init() {
+       rl.AddFileSystem(ASSETS)
+}
 
 func (game *Game) run() {
        var update = func() {
```

This will embed the assets folder into the webassembly binary. While right now the folder is a single image, if we wanted other tilesets or audio later, this line will have us covered.

We can validate this by quickly printing out a single image on the screen by making the following change to `game.go`:
```diff
@@ -1,6 +1,8 @@
 package main
 
-import rl "github.com/gen2brain/raylib-go/raylib"
+import (
+       rl "github.com/gen2brain/raylib-go/raylib"
+)
 
 type Game struct {
        spritesheet rl.Texture2D
@@ -18,8 +20,9 @@ func (g *Game) unloadGame() {
 
 func (g *Game) render() {
        rl.BeginDrawing()
-       rl.ClearBackground(rl.RayWhite)
-       rl.DrawText("Hello, World!", 20, 20, 20, rl.Blue)
+       rl.ClearBackground(rl.Black)
+       rl.DrawTexturePro(
+               g.spritesheet, rl.NewRectangle(16, 0, 16, 16), rl.NewRectangle(80, 80, 16, 16), rl.Vector2{X: 0, Y: 0}, 0, rl.White)
        rl.EndDrawing()
 }
```

The `DrawTexturePro` function lets us take a spritesheet, define a source rectangle (with the sprites being 16x16, the first smiley face is at X position 1, y position 0 - or `(16, 0)`), transpose it to a destination rectangle, and then define an origin and rotation point and a tint.
If you were to build and run this now, you would notice a few things:
1. The image background is pink, when the screen background is black (assuming you are using your own downloaded copy of the source image)
2. It's REALLY SMALL

To address the size is easy - the height and width arguments of the second rectangle (defined as `rl.NewRectangle(80, 80, 16, 16)`) need to be changed. For example, to double the size of the texture, you could define the destination as `rl.NewRectangle(80, 80, 32, 32)`.

To address the background color, however, is a bit trickier. One gap in the webassembly package is that Images are not supported. This means we cannot manipulate the images at runtime, because they aren't stored in CPU memory. The textures are loaded from the GPU, so while we can tint images we cannot directly manipulate pixel data. While there are certainly ways we could get around this with code - for example, building a tool that reads the image, creates a new texture that blanks the desired color out, and saves the texture to a new file - I opted for a simpler approach. Any basic pixel editing program (I use asperite, although any paint program should work) can erase pixels. I made a transparent color and used the bucket tool in asperite to blank out the pink background color. The image stored in the assets folder is updated as of the part-1 branch, meaning the image is now transparent. If you download the version in the assets folder, you don't need to blank out pixel values yourself.

If you rebuild and run the web build, you should still see the image drawn to the screen - if you do, this means that the images were embedded into the web assembly binary successfully! Since there's only one source image we'll be operating with, we shouldn't run into any more image problems with our program, regardless of whether it's a desktop or web build.

## Refactoring our drawing code
Before we proceed to image movement, let's take a quick step back. In drawing our simple smiley face to the screen, we've exposed a few problems that will only get worse over time:
* We're drawing a smiley face - but what about '@'?
* There's a lot of magic math happening - we're hard-coding values in all over the place!
* We're explicitly writing the `DrawTexturePro` call in the game render function - what about once we have walls, doors, items, monsters, etc... will we need to write a draw line for every single thing?

To solve a lot of these problems, we're going to create a new entity struct and a render function that will allow us to more easily instantiate entities we want to draw on screen, and avoid some of the magic math we're doing right now.

Let's start by creating a new file called `drawable_entity.go` and add the following:
```
package main

import (
	"image/color"

	rl "github.com/gen2brain/raylib-go/raylib"
)

const BASE_SPRITE_WIDTH int = 16
const BASE_SPRITE_HEIGHT int = 16

type DrawableEntity struct {
	game         *Game
	x            int
	y            int
	spritesheetX int // X position
	spritesheetY int
	scale        int
	tint         color.RGBA
}

func initDrawableEntity(g *Game, x int, y int, sx int, sy int, s int, t color.RGBA) DrawableEntity {
	return DrawableEntity{
		game:         g,
		x:            x,
		y:            y,
		spritesheetX: sx,
		spritesheetY: sy,
		scale:        s,
		tint:         t,
	}
}

func (de *DrawableEntity) render() {
	rl.DrawTexturePro(
		de.game.spritesheet,
		rl.NewRectangle(
			float32(de.spritesheetX*BASE_SPRITE_WIDTH),
			float32(de.spritesheetY*BASE_SPRITE_HEIGHT),
			float32(BASE_SPRITE_WIDTH),
			float32(BASE_SPRITE_HEIGHT),
		),
		rl.NewRectangle(
			float32(de.x*de.scale*BASE_SPRITE_WIDTH),
			float32(de.y*de.scale*BASE_SPRITE_HEIGHT),
			float32(BASE_SPRITE_WIDTH*de.scale),
			float32(BASE_SPRITE_HEIGHT*de.scale),
		),
		rl.Vector2{X: 0, Y: 0},
		0,
		de.tint,
	)
}
```
This drawable entity is going to be incredibly useful for drawing anything we want to the screen. As we'll see later, this struct can even be embedded into other structs, meaning a player, a potion, a goblin, and a wall can all use the same drawable entity code to define where and how we want to draw the entity.

The code itself should look pretty similar to what we had before. The main differences here are:
* We've defined constants for sprite height and width - this will allow us to think in terms of the spritesheet grid when defining the part of the texture we want to draw, instead of doing the math ourselves for every definition
* We've "hardcoded" the origin and rotation elements of the draw call - as we won't have rotating objects in this tutorial, we no longer need to think about this part
* We've included a 'scale' concept - this will mean that we can define per-sprite and global scale concepts, and can resize the window as needed
* With the constants for sprite size and the scale concept, we can now define x and y position on the screen in terms of grid space - similar to how libtcod allows us to increment the x or y position by 1, and see the character show up on the next spot in the 'grid'

With this drawable entity concept in place, let's refactor our game code a little bit. In `game.go`:
```diff
@@ -6,12 +6,16 @@ import (
 
 type Game struct {
        spritesheet rl.Texture2D
+       player      DrawableEntity
 }
 
 func initGame() Game {
-       return Game{
+       game := Game{
                spritesheet: rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
        }
+       game.player = initDrawableEntity(&game, 4, 4, 0, 4, 2, rl.White)
+       return game
 }
 
 func (g *Game) unloadGame() {
@@ -21,8 +25,7 @@ func (g *Game) unloadGame() {
 func (g *Game) render() {
        rl.BeginDrawing()
        rl.ClearBackground(rl.Black)
-       rl.DrawTexturePro(
-               g.spritesheet, rl.NewRectangle(16, 0, 16, 16), rl.NewRectangle(80, 80, 16, 16), rl.Vector2{X: 0, Y: 0}, 0, rl.White)
+       g.player.render()
        rl.EndDrawing()
 }
```

Here, we've added a player to the game - since there's only going to be a single player (you!), we can add the player directly to the game. We'll want to handle enemies and other entities later in a more scalable fashion. We've also defined the position of the player (4, 4) and the position of the sprite on the sprite sheet (0, 4) in terms of the 'grid', and not specific pixels. Finally, we're calling the render function on the drawable entity instead of calling the draw texture pro function directly.

There's one other piece we want to handle here - the scale of the player right now is at 2, making it twice as large. However, the screen is _not_ twice as large, meaning the player is taking up a much larger portion of the screen real estate. We'll want to allow the screen as a whole to scale up, and (optionally) scale the player up separately. Let's add that functionality now.

First, in `main.go`:
```diff
@@ -2,8 +2,12 @@ package main
 
 import rl "github.com/gen2brain/raylib-go/raylib"
 
+var WindowGridWidth int = 80
+var WindowGridHeight int = 50
+var Scale int = 2
+
 func main() {
-       rl.InitWindow(800, 600, "Hello World")
+       rl.InitWindow(int32(WindowGridWidth*Scale*BASE_SPRITE_WIDTH), int32(WindowGridHeight*Scale*BASE_SPRITE_HEIGHT), "Hello World")
        rl.InitAudioDevice()
        rl.SetTargetFPS(60)
```

This lets us define the screen in terms of grid spaces - similar to the libtcod tutorial, we've now defined a basic "80x50" window. It also lets us set a scale that the window will respect - otherwise, scaled up sprites would take up a disproportionate amount of screen space. The reason we defined the width, height, and scale as variables (and not constants) is to allow us the flexibility to rescale and resize the game later. The 80*50 grid with a scale of 2 is big enough to see what we're doing for now, but we may want to change these values later at runtime.

Next, in `game.go`:
```diff
@@ -13,7 +13,7 @@ func initGame() Game {
        game := Game{
                spritesheet: rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
        }
-       game.player = initDrawableEntity(&game, 4, 4, 0, 4, 2, rl.White)
+       game.player = initDrawableEntity(&game, 4, 4, 0, 4, Scale, rl.White)
        return game
 }
```
This defines the player at the window scale. We don't want the player to be any bigger than a single grid wide, so we want to pin the player to the window scale. If, in the future, we wanted multi-tile entities, we could manipulate the scale of the entity as a factor of the window scale.

## Moving the player
Now that we've drawn our player to the screen, it's time to move the player around! Compared to the rendering code above, this will actually be pretty straight forward to write. We already 'handle input' in the game code - we just aren't doing anything _with_ the input. In `game.go`, add the following:
```diff
@@ -30,4 +30,27 @@ func (g *Game) render() {
 
 func (g *Game) update() {}
 
-func (g *Game) handleInput() {}
+func (g *Game) handleInput() {
+       switch rl.GetKeyPressed() {
+       case rl.KeyLeft, rl.KeyKp4, rl.KeyH:
+               g.player.x -= 1
+       case rl.KeyRight, rl.KeyKp6, rl.KeyL:
+               g.player.x += 1
+       case rl.KeyUp, rl.KeyKp8, rl.KeyK:
+               g.player.y -= 1
+       case rl.KeyDown, rl.KeyKp2, rl.KeyJ:
+               g.player.y += 1
+       case rl.KeyY, rl.KeyKp7:
+               g.player.y -= 1
+               g.player.x -= 1
+       case rl.KeyU, rl.KeyKp9:
+               g.player.y -= 1
+               g.player.x += 1
+       case rl.KeyB, rl.KeyKp1:
+               g.player.y += 1
+               g.player.x -= 1
+       case rl.KeyN, rl.KeyKp3:
+               g.player.y += 1
+               g.player.x += 1
+       }
+}
```
That's all there is! Here, we've added cardinal direction support for the arrow keys, 8-direction support using the keyboard numpad, and 8-direction support using the 'vi' keys (for players without a numpad). Of course, as soon as you build this and run it, you'll quickly discover something - the player can go off the screen! We're going to handle that by clamping player position on the screen. In `drawable_entity.go`:
```diff
@@ -51,3 +51,9 @@ func (de *DrawableEntity) render() {
                de.tint,
        )
 }
+
+func (de *DrawableEntity) update() {
+       // Clamp the player position to the screen
+       de.x = int(rl.Clamp(float32(de.x), 0, float32(WindowGridWidth-1)))
+       de.y = int(rl.Clamp(float32(de.y), 0, float32(WindowGridHeight-1)))
+}
```

Raylib-Go has a clamp function that comes in handy here - we can define the value being clamped, as well as min and max values. The output can be assigned back to the drawable entity. Boot up the game again, and you'll see the player is stuck on screen. Remember, the x and y values are grid-based, which is why our max values are just the grid width and height. We also subtract one from the 'max' values - this is because the drawn position is from the top-left of the sprite, and we need to leave buffer on the bottom and right edges of the screen to still show the player sprite.

In order to exercise this code, we need to add the following to `game.go`:
```diff
@@ -28,9 +28,7 @@ func (g *Game) render() {
        rl.EndDrawing()
 }
 
-func (g *Game) update() {}
+func (g *Game) update() {
+       g.player.update()
+}
```

## Respecting keys that are down, not just pressed
At this point, we've got a player that can be drawn to the screen and moved around. However, the player only moves once per key press. Sometimes, especially on larger maps, we'll want the player to keep moving without us hammering the move key. This is a bit more verbose with raylib - we can check to see if a key is down, but then we'll need to loop through _every_ key we have support for! In addition, what if the player has multiple move keys pressed? If the player presses down _and_ J, do they move twice as fast?

TODO: Implement keydown functionality