Welcome to Part 2 of the tutorial! You'll notice that the title of this page is different from the corresponding libtcod tutorial. This is because we kind of already have render functions and a generic entity (thanks to the DrawableEntity struct, which we embedded into our player). We also have the equivalent of our engine class present in `game.go`! So we're going to pick up roughly halfway through the libtcod Part 2, defining tile types to draw a map.

In the original tutorial, there's a lot of numpy work happening to define tiles in a performant way that allows us to iterate over the tiles. However, we don't need to be (AS) concerned with performance here - Go is a much speedier language than Python, and Raylib is also pretty performant. However, there are some good lessons to pull from the numpy approach, so let's outline our design a little bit

* We'll have a map concept that (initially) will represent the entirety of our dungeon map
* This map will be a 1D slice of Tile objects, where each tile will be an instance of one of several basic tile types - initially, just walls and floors
* We'll use a utility function to translate a 2D coordinate (using our existing grid system) into a 1D index, as well as take the 1D index and project it back into a 2D coordinate system
* Since we'll have tile types present, we can add some basic functionality (such as "can this tile be entered") which will allow us to simulate solid objects like walls from moveable types like floors
* Every render call, we'll iterate over the items in the slice, rendering each item (with a foreground represented by the glyph, and a background defined by a basic rectangle) before rendering the player on top

As a bonus, we'll also incorporate a basic camera system - this will allow our maps (and eventually dungeons) to span much further than a single screen. So, let's get started!

## Setting up tile types and utilities
The first thing we'll do in this section is create a new file, `tiles.go`. In the file, add the following:
```
package main

import (
	"image/color"

	rl "github.com/gen2brain/raylib-go/raylib"
)

type TileGraphic struct {
	Glyph   string
	FGColor color.RGBA
	BGColor color.RGBA
}

type Tile struct {
	Walkable    bool
	Transparent bool
	DarkGraphic TileGraphic
}

func NewTile(walkable bool, transparent bool, darkGraphic TileGraphic) Tile {
	return Tile{
		Walkable:    walkable,
		Transparent: transparent,
		DarkGraphic: darkGraphic,
	}
}

/* Tile types */
var Floor Tile = NewTile(true, true, TileGraphic{Glyph: ".", FGColor: rl.Gray, BGColor: rl.Black})

var Wall Tile = NewTile(false, false, TileGraphic{Glyph: "#", FGColor: rl.White, BGColor: rl.Black})
```

This roughly follows the libtcod tutorial approach:
* The graphic_dt datatype is now the TileGraphic type
* The tile_dt datatype is now the Tile type
* We retain the new tile helper function (NewTile)
* We instantiate a couple of tile types - one for the floor, and another for the wall

Now, we'll need somewhere to put these tiles. Remember, the map is going to be a 1D array of all the tiles. However, we'll still want a game map struct to hold this 1D array, as well as a couple of additional pieces of useful information. Create a new file `game_map.go` and add the following:
```
package main

import (
	"slices"
)

type GameMap struct {
	Tiles  []Tile
	Width  int
	Height int
}

type MapCoords struct {
	X int
	Y int
}

func NewGameMap(width int, height int) GameMap {
	gameMap := GameMap{
		Width:  width,
		Height: height,
	}
	gameMap.Tiles = slices.Repeat([]Tile{Floor}, width*height)
        gameMap.Tiles[5] = Wall
	gameMap.Tiles[5+width] = Wall
	gameMap.Tiles[5+2*width] = Wall
	return gameMap
}

func (g GameMap) CoordToIndex(coords MapCoords) int {
	return coords.Y*g.Width + coords.X
}

func (g GameMap) IndexToCoord(index int) MapCoords {
	return MapCoords{
		X: index % g.Width,
		Y: index / g.Width,
	}
}

func (g GameMap) IsInBounds(coords MapCoords) bool {
	return g.CoordToIndex(coords) < len(g.Tiles)
}
```

This is _mostly_ similar to what we see in the libtcod tutorial - we have a GameMap struct that holds the tiles and height and width of the map. We also have a function to return the map, initializing the height and width from input. Right now, the tiles array is being set using the `slices.Repeat` function in Go - returning a single-item slice of tiles (holding the Floor tile) for the number of times equal to the height of the map by the width of the map. We also initialize a few tiles in a vertical line on the left side to be walls.

You'll also notice a few functions _on_ the game map object. One is the `IsInBounds` function - this determines if a given input coordinate is in bounds on the map. The other two functions, however, are utilities to help us translate the X,Y coordinate (defined as a MapCoords struct) into an index on the tiles array, as well as perform the reverse. Converting to an index is used for IsInBounds, and both utilities will be used extensively when processing game logic and rendering logic.

Now that we have a game map, lets embed that game map into the game object! In `game.go`, add the following:
```diff
@@ -10,6 +10,7 @@ type Game struct {
        spritesheet                rl.Texture2D
        player                     Player
        playerInputCooldownCounter int
+       gameMap                    GameMap
 }
 
 func initGame() Game {
@@ -18,6 +19,7 @@ func initGame() Game {
                playerInputCooldownCounter: PLAYER_INPUT_COOLDOWN,
        }
        game.player = initPlayer(&game, 4, 4, 0, 4, Scale, rl.White)
+       game.gameMap = NewGameMap(WindowGridWidth, WindowGridHeight)
        return game
 }
```

Now, we have the map stored in the game, and can use it as needed! Build and run the game and you should see .... exactly what you saw before. That's because we aren't actually rendering the map yet!

## Rendering tiles to the screen
The libtcod implemented this as part of the map right off the bat, but here is one of the areas where we're going to hit a bit of a 'snag' with using a more general framework like Raylib. With libtcod, we can define the 'string' that is provided, and the framework translates that into the glyph we need. Here, however, we don't have that functionality - we'll need to build something similar ourselves.

Create a new file `glyphs.go`, and add the following:
```
package main

type Glyph struct {
	GX int // X position on the spritesheet
	GY int // Y position on the spritesheet
}

var PlayerGlyph Glyph = Glyph{GX: 0, GY: 4} // @
var FloorGlyph Glyph = Glyph{GX: 14, GY: 2} // .
var WallGlyph Glyph = Glyph{GX: 3, GY: 2}   // #
```

This is a small file, but it will allow us to map specific glyphs (the symbols on the spritesheet) with the X,Y coordinates in the spritesheets. We've added three glyphs here - the floor and wall glyphs, as well as the player glyph. Remember, we were initializing the player for drawable entity already by passing in the x and y positions directly. Let's refactor this a bit (and it will show us how to get other glyphs handed in render functions!). In `drawable_entity.go`, let's refactor the spritesheetX and spritesheetY fields into a glyph:
```diff
@@ -10,24 +10,22 @@ const BASE_SPRITE_WIDTH int = 16
 const BASE_SPRITE_HEIGHT int = 16
 
 type DrawableEntity struct {
-       game         *Game
-       x            int
-       y            int
-       spritesheetX int // X position
-       spritesheetY int
-       scale        int
-       tint         color.RGBA
+       game  *Game
+       x     int
+       y     int
+       glyph Glyph
+       scale int
+       tint  color.RGBA
 }
 
-func initDrawableEntity(g *Game, x int, y int, sx int, sy int, s int, t color.RGBA) DrawableEntity {
+func initDrawableEntity(g *Game, x int, y int, gl Glyph, s int, t color.RGBA) DrawableEntity {
        return DrawableEntity{
-               game:         g,
-               x:            x,
-               y:            y,
-               spritesheetX: sx,
-               spritesheetY: sy,
-               scale:        s,
-               tint:         t,
+               game:  g,
+               x:     x,
+               y:     y,
+               glyph: gl,
+               scale: s,
+               tint:  t,
        }
 }
 
@@ -35,8 +33,8 @@ func (de *DrawableEntity) render() {
        rl.DrawTexturePro(
                de.game.spritesheet,
                rl.NewRectangle(
-                       float32(de.spritesheetX*BASE_SPRITE_WIDTH),
-                       float32(de.spritesheetY*BASE_SPRITE_HEIGHT),
+                       float32(de.glyph.GX*BASE_SPRITE_WIDTH),
+                       float32(de.glyph.GY*BASE_SPRITE_HEIGHT),
                        float32(BASE_SPRITE_WIDTH),
                        float32(BASE_SPRITE_HEIGHT),
                ),
```

While we're at it, we also have a struct we can use to represent the x and y coordinates of the player - `MapCoords`! Let's add that in too
```diff
@@ -10,22 +10,20 @@ const BASE_SPRITE_WIDTH int = 16
 const BASE_SPRITE_HEIGHT int = 16
 
 type DrawableEntity struct {
-       game  *Game
-       x     int
-       y     int
-       glyph Glyph
-       scale int
-       tint  color.RGBA
+       game      *Game
+       mapCoords MapCoords
+       glyph     Glyph
+       scale     int
+       tint      color.RGBA
 }
 
-func initDrawableEntity(g *Game, x int, y int, gl Glyph, s int, t color.RGBA) DrawableEntity {
+func initDrawableEntity(g *Game, m MapCoords, gl Glyph, s int, t color.RGBA) DrawableEntity {
        return DrawableEntity{
-               game:  g,
-               x:     x,
-               y:     y,
-               glyph: gl,
-               scale: s,
-               tint:  t,
+               game:      g,
+               mapCoords: m,
+               glyph:     gl,
+               scale:     s,
+               tint:      t,
        }
 }
 
@@ -39,8 +37,8 @@ func (de *DrawableEntity) render() {
                        float32(BASE_SPRITE_HEIGHT),
                ),
                rl.NewRectangle(
-                       float32(de.x*de.scale*BASE_SPRITE_WIDTH),
-                       float32(de.y*de.scale*BASE_SPRITE_HEIGHT),
+                       float32(de.mapCoords.X*de.scale*BASE_SPRITE_WIDTH),
+                       float32(de.mapCoords.Y*de.scale*BASE_SPRITE_HEIGHT),
                        float32(BASE_SPRITE_WIDTH*de.scale),
                        float32(BASE_SPRITE_HEIGHT*de.scale),
                ),
@@ -52,6 +50,6 @@ func (de *DrawableEntity) render() {
 
 func (de *DrawableEntity) update() {
        // Clamp the player position to the screen
-       de.x = int(rl.Clamp(float32(de.x), 0, float32(WindowGridWidth-1)))
-       de.y = int(rl.Clamp(float32(de.y), 0, float32(WindowGridHeight-1)))
+       de.mapCoords.X = int(rl.Clamp(float32(de.mapCoords.X), 0, float32(WindowGridWidth-1)))
+       de.mapCoords.Y = int(rl.Clamp(float32(de.mapCoords.Y), 0, float32(WindowGridHeight-1)))
 }
```

You should notice now that we have several errors in `player.go`, however. We need to update the drawable entity initialization to make use of the new glyph and map coordinate structures. In `player.go`, make the following changes:
```diff
@@ -8,10 +8,10 @@ type Player struct {
        movementActionSet map[MovementAction]bool
 }
 
-func initPlayer(g *Game, x int, y int, sx int, sy int, s int, t color.RGBA) Player {
+func initPlayer(g *Game, m MapCoords, gl Glyph, s int, t color.RGBA) Player {
        return Player{
                game:              g,
-               drawableEntity:    initDrawableEntity(g, x, y, sx, sy, s, t),
+               drawableEntity:    initDrawableEntity(g, m, gl, s, t),
                movementActionSet: map[MovementAction]bool{},
        }
 }
@@ -24,8 +24,8 @@ func (p *Player) update() {
        // Process movements from movement action
        for movement := range p.movementActionSet {
                movementDelta := MOVEMENT_DELTAS[movement]
-               p.drawableEntity.x += movementDelta.dx
-               p.drawableEntity.y += movementDelta.dy
+               p.drawableEntity.mapCoords.X += movementDelta.dx
+               p.drawableEntity.mapCoords.Y += movementDelta.dy
 
                // Clear the movement from the action set
                delete(p.movementActionSet, movement)
```

This, in turn, will cause a problem in `game.go` as we've changed the signature of `initPlayer`. Let's go fix that too:
```diff
@@ -18,7 +18,7 @@ func initGame() Game {
                spritesheet:                rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
                playerInputCooldownCounter: PLAYER_INPUT_COOLDOWN,
        }
-       game.player = initPlayer(&game, 4, 4, 0, 4, Scale, rl.White)
+       game.player = initPlayer(&game, MapCoords{X: 4, Y: 4}, PlayerGlyph, Scale, rl.White)
        game.gameMap = NewGameMap(WindowGridWidth, WindowGridHeight)
        return game
 }
```

Here, we're defining the explicit X and Y coordinates for the map coordinates. However, we're leveraging the pre-defined PlayerGlyph object to define the player glyph we'll be using. If you build and run the game now, things should work as they did before. But with this refactoring done, we can more easily render the floors and walls. First, let's do for tiles what we did for the player entity - refactor to a glyph object. In `tiles.go`, make the following changes:
```diff
@@ -7,9 +7,9 @@ import (
 )
 
 type TileGraphic struct {
-       Glyph   string
-       FGColor color.RGBA
-       BGColor color.RGBA
+       TileGlyph Glyph
+       FGColor   color.RGBA
+       BGColor   color.RGBA
 }
 
 type Tile struct {
@@ -27,6 +27,6 @@ func NewTile(walkable bool, transparent bool, darkGraphic TileGraphic) Tile {
 }
 
 /* Tile types */
-var Floor Tile = NewTile(true, true, TileGraphic{Glyph: ".", FGColor: rl.Gray, BGColor: rl.Black})
+var Floor Tile = NewTile(true, true, TileGraphic{TileGlyph: FloorGlyph, FGColor: rl.Gray, BGColor: rl.Black})
 
-var Wall Tile = NewTile(false, false, TileGraphic{Glyph: "#", FGColor: rl.White, BGColor: rl.Black})
+var Wall Tile = NewTile(false, false, TileGraphic{TileGlyph: WallGlyph, FGColor: rl.White, BGColor: rl.Black})
```

I've renamed the `Glyph` field to `TileGlyph` to avoid confusion between type and field. Now that we're operating with glyphs and not spritesheet coords, we can build our map rendering. However, there's a _lot_ of common functionality between how we render drawable entities, and how we'd render a tile. This is another area where we can refactor things nicely. So let's create one more file called `render_utilities.go`. This file will house various functions we need to make rendering easier, and we'll start by including a function to take in a tile-based graphic and render it to the screen. Let's add the following to the new file:
```
package main

import (
	"image/color"

	rl "github.com/gen2brain/raylib-go/raylib"
)

func RenderTileBasedGraphic(g *Game, gl Glyph, m MapCoords, scale int, tint color.RGBA) {
	rl.DrawTexturePro(
		g.spritesheet,
		rl.NewRectangle(
			float32(gl.GX*BASE_SPRITE_WIDTH),
			float32(gl.GY*BASE_SPRITE_HEIGHT),
			float32(BASE_SPRITE_WIDTH),
			float32(BASE_SPRITE_HEIGHT),
		),
		rl.NewRectangle(
			float32(m.X*scale*BASE_SPRITE_WIDTH),
			float32(m.Y*scale*BASE_SPRITE_HEIGHT),
			float32(BASE_SPRITE_WIDTH*scale),
			float32(BASE_SPRITE_HEIGHT*scale),
		),
		rl.Vector2{X: 0, Y: 0},
		0,
		tint,
	)
}
```

This is functionally the same as the render function in `drawable_entity.go`. Let's go back to `drawable_entity.go` and start calling this function instead
```diff
@@ -28,24 +28,7 @@ func initDrawableEntity(g *Game, m MapCoords, gl Glyph, s int, t color.RGBA) Dra
 }
 
 func (de *DrawableEntity) render() {
-       rl.DrawTexturePro(
-               de.game.spritesheet,
-               rl.NewRectangle(
-                       float32(de.glyph.GX*BASE_SPRITE_WIDTH),
-                       float32(de.glyph.GY*BASE_SPRITE_HEIGHT),
-                       float32(BASE_SPRITE_WIDTH),
-                       float32(BASE_SPRITE_HEIGHT),
-               ),
-               rl.NewRectangle(
-                       float32(de.mapCoords.X*de.scale*BASE_SPRITE_WIDTH),
-                       float32(de.mapCoords.Y*de.scale*BASE_SPRITE_HEIGHT),
-                       float32(BASE_SPRITE_WIDTH*de.scale),
-                       float32(BASE_SPRITE_HEIGHT*de.scale),
-               ),
-               rl.Vector2{X: 0, Y: 0},
-               0,
-               de.tint,
-       )
+       RenderTileBasedGraphic(de.game, de.glyph, de.mapCoords, de.scale, de.tint)
 }
 
 func (de *DrawableEntity) update() {
```

Now, we can _finally_ implement the render function for the map! Back in `game_map.go`, let's make the following changes:
```diff
@@ -2,9 +2,12 @@ package main
 
 import (
        "slices"
+
+       rl "github.com/gen2brain/raylib-go/raylib"
 )
 
 type GameMap struct {
+       game   *Game
        Tiles  []Tile
        Width  int
        Height int
@@ -15,8 +18,9 @@ type MapCoords struct {
        Y int
 }
 
-func NewGameMap(width int, height int) GameMap {
+func NewGameMap(g *Game, width int, height int) GameMap {
        gameMap := GameMap{
+               game:   g,
                Width:  width,
                Height: height,
        }
@@ -41,3 +45,9 @@ func (g GameMap) IndexToCoord(index int) MapCoords {
 func (g GameMap) IsInBounds(coords MapCoords) bool {
        return g.CoordToIndex(coords) < len(g.Tiles)
 }
+
+func (g GameMap) render() {
+       for index, tile := range g.Tiles {
+               RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, g.IndexToCoord(index), Scale, rl.White)
+       }
+}
```

So now, we have our render function for our game map - by iterating over every tile in the array, and using the TileBasedGraphic render function, we can easily render every tile. We _did_ need to add a game reference in to the game map to call it in the render, so we'll need to update the call of the map initialization. Let's make that change, as well as call the render function in `game.go`:
```diff
@@ -19,7 +19,7 @@ func initGame() Game {
                playerInputCooldownCounter: PLAYER_INPUT_COOLDOWN,
        }
        game.player = initPlayer(&game, MapCoords{X: 4, Y: 4}, PlayerGlyph, Scale, rl.White)
-       game.gameMap = NewGameMap(WindowGridWidth, WindowGridHeight)
+       game.gameMap = NewGameMap(&game, WindowGridWidth, WindowGridHeight)
        return game
 }
 
@@ -30,6 +30,7 @@ func (g *Game) unloadGame() {
 func (g *Game) render() {
        rl.BeginDrawing()
        rl.ClearBackground(rl.Black)
+       g.gameMap.render()
        g.player.render()
        rl.EndDrawing()
 }
```

If you build and run now, you should finally see the walls and floor (represented by dots) on the screen! However, if you're moving around you'll see some issues. The first one is that _everything_ is white, even though we have different colors assigned to the items. This is actually a bug that was introduced in the initial render implementation of `game_map`. The color being displayed is the one passed into the render function as the 'tint' variable. So, we just need to make a quick fix to that in `game_map.go`:
```diff
@@ -2,8 +2,6 @@ package main
 
 import (
        "slices"
-
-       rl "github.com/gen2brain/raylib-go/raylib"
 )
 
 type GameMap struct {
@@ -48,6 +46,6 @@ func (g GameMap) IsInBounds(coords MapCoords) bool {
 
 func (g GameMap) render() {
        for index, tile := range g.Tiles {
-               RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, g.IndexToCoord(index), Scale, rl.White)
+               RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, g.IndexToCoord(index), Scale, tile.DarkGraphic.FGColor)
        }
 }
```

Build and run now, and there should be different colors for the floor. To make things even clearer, I've updated the color of the Wall tile graphic to be `rl.Brown` instead. The second issue you may have noticed already is that we can walk through the walls - that is an easier fix, but we'll cover that below.

## Processing movement against tile types
Right now, our player movement code just looks at whether the player is on the screen after the move is processed. Specifically, we are queuing up MovementAction objects in the player `movementActionSet`, and on an update we process the deltas of the movement and update the player position accordingly. We're also currently handling out of bounds issues by clamping the player position to the screen. 

What we want to do is, prior to cementing the proposed movement action and updating the player position, validating the new target position. This validation will cover two things: whether the target position is 'in bounds', and whether the target position is 'walkable'. Let's add that validation in `player.go`:
```diff
@@ -24,13 +24,28 @@ func (p *Player) update() {
        // Process movements from movement action
        for movement := range p.movementActionSet {
                movementDelta := MOVEMENT_DELTAS[movement]
-               p.drawableEntity.mapCoords.X += movementDelta.dx
-               p.drawableEntity.mapCoords.Y += movementDelta.dy
+
+               // Find the target coordinates
+               targetCoords := p.drawableEntity.mapCoords
+               targetCoords.X += movementDelta.dx
+               targetCoords.Y += movementDelta.dy
+
+               if p.isValidMovementTarget(targetCoords) {
+                       p.drawableEntity.mapCoords = targetCoords
+               }
 
                // Clear the movement from the action set
                delete(p.movementActionSet, movement)
        }
+}
+
+func (p *Player) isValidMovementTarget(targetCoords MapCoords) bool {
+       // Validate the target position is in bounds
+       if !p.game.gameMap.IsInBounds(targetCoords) {
+               return false
+       }
 
-       // Clamp the position of the player's drawable entity
-       p.drawableEntity.update()
+       // Validate the target position is walkable, assuming it's in bounds
+       targetIndex := p.game.gameMap.CoordToIndex(targetCoords)
+       return p.game.gameMap.Tiles[targetIndex].Walkable
 }
```

If you were to build and run this, you'd see that the walls can no longer be walked through! However, you'll also notice a bug if you try to go off the top of the screen - the game crashes, and the console will complain about an out of bounds index when getting the tile we're attempting to check Walkable on. How is this possible? Aren't we already confirming we're in bounds?

Turns out, there's a bug with the IsInBounds function - all we're currently checking is whether the index is less than the length of the tiles array. This means any negative index is still 'in bounds', and getting the index from a set of coordinates does not validate that the index is valid or not. If we were to clamp the index, we'd still have an issue if we walked off the sides of the screen, though - the coordinates would map to the previous (or next) block in the tiles slice, but the entity would be 'off screen' and wouldn't be visible. So let's update the IsInBounds function in `game_map.go`:
```diff
@@ -41,7 +41,7 @@ func (g GameMap) IndexToCoord(index int) MapCoords {
 }
 
 func (g GameMap) IsInBounds(coords MapCoords) bool {
-       return g.CoordToIndex(coords) < len(g.Tiles)
+       return coords.X >= 0 && coords.X < g.Width && coords.Y >= 0 && coords.Y < g.Height
 }
 
 func (g GameMap) render() {
```

Now, if you use the app you'll see proper bounds handling and solid walls.

## Using a camera for bigger maps
This last part isn't part of the libtcod tutorial, but it's something that's always bugged me. Sometimes, we just want REALLY BIG MAPS! But the movement and render logic makes this impossible - we create a 'terminal' and a map that matches the terminal size, and just render the map in full. What about when we start rendering UI elements? Or want a larger map than the screen?

Thankfully, Raylib offers a helpful 2D camera struct that we can leverage to center the camera on the player, and decouple screen size from map size. The amount of code we need to write here is pretty small, but the concept is a bit trickier to understand so I'll break it down in a bit more detail. 

First, we need to understand a bit about the Raylib 2D camera. I'd highly suggest watching https://www.youtube.com/watch?v=zkjDU3zmk40 - it's < 10 minutes, but helps define the major components of the camera. In summary, however, there are a few key points to keep in mind.

The Camera2D has four components:
* Target: This is the point (in 'world space') that you want the camera centered around
* Offset: This is the point (in 'screen space') that you want the target shown at
* Rotation: The rotation of the camera
* Zoom: The zoom of the camera

There are two concepts above that deserve a bit more detail - 'world' space and 'screen' space. World space is the point in the game world - up until now, this has been as large as the screen. But if we want the game world to be bigger than the screen (i.e. parts of the map are off screen), then the 'world' space will sometimes point to places off screen. World space lets us define the part of the game world we want to show.

Screen space, on the other hand, is the screen (or viewport) that the player is viewing. This is the 'terminal window' we've been emulating so far, and is going to be boxed to a specific size regardless of how big the game world is.

Our goal with the camera is to update the position of the camera so that it is always centered on the player, and the world space moves in and out of view depending on how the player moves. There are some fancier ways we can handle cameras - for example, clamping the camera so that the player is no longer centered when they get to the edge of the screen - but for this tutorial we're going to keep things simple and say the player is always in the center. We'll soon have a way to hide unseen and 'out of sight' elements anyway, so a simple grid-based camera is sufficient.

So, with that pre-amble out of the way, let's set up the camera! In `game.go`, let's first build our camera:
```diff
@@ -11,6 +11,7 @@ type Game struct {
        player                     Player
        playerInputCooldownCounter int
        gameMap                    GameMap
+       camera                     rl.Camera2D
 }
 
 func initGame() Game {
@@ -20,6 +21,12 @@ func initGame() Game {
        }
        game.player = initPlayer(&game, MapCoords{X: 4, Y: 4}, PlayerGlyph, Scale, rl.White)
        game.gameMap = NewGameMap(&game, WindowGridWidth, WindowGridHeight)
+       game.camera = rl.Camera2D{
+               Target:   rl.Vector2{X: float32(game.player.drawableEntity.mapCoords.X * Scale * BASE_SPRITE_WIDTH), Y: float32(game.player.drawableEntity.mapCoords.Y * Scale * BASE_SPRITE_HEIGHT)},
+               Offset:   rl.Vector2{X: float32(rl.GetScreenWidth()) / 2, Y: float32(rl.GetScreenHeight()) / 2},
+               Rotation: 0,
+               Zoom:     1,
+       }
        return game
 }
``` 

This defines a camera object within the game struct, and initializes that camera alongside the game. As part of initialization, we are targeting the player's position in 'world space', translating the map coordinates into an actual location - we already do this in `main.go` to initialize the window. Remember, while up until now the screen and world space have been the same size, we now want the world space to be larger.

Next, we need to update our rendering function for the game to apply the camera to the world and player elements. Again, in `game.go`:
```diff
@@ -30,8 +37,10 @@ func (g *Game) unloadGame() {
 func (g *Game) render() {
        rl.BeginDrawing()
        rl.ClearBackground(rl.Black)
+       rl.BeginMode2D(g.camera)
        g.gameMap.render()
        g.player.render()
+       rl.EndMode2D()
        rl.EndDrawing()
 }
```

Now that we have our camera and are using it to render to the screen, let's make sure that the camera is always centered around the player. In the update function, let's do the following:
```diff
@@ -39,6 +48,9 @@ func (g *Game) update() {
        // Update the player
        g.player.update()
 
+       // Update the camera
+       g.camera.Target = rl.Vector2{X: float32(g.player.drawableEntity.mapCoords.X * Scale * BASE_SPRITE_WIDTH), Y: float32(g.player.drawableEntity.mapCoords.Y * Scale * BASE_SPRITE_HEIGHT)}
+
        // Update the cooldown timer
        g.playerInputCooldownCounter = max(0, g.playerInputCooldownCounter-1)
 }
```

And that's all there is to it! Now, there are a couple of items we'll need to modify to not only see the work we've done, but also clean things up a bit.

First, you might have noticed that the camera offers a zoom component, but we're already functionally getting 'zoom' by using the scale variable. Let's remove the concept of 'scale' and leverage the camera's zoom to get the same effect. In `desktop_env.go`:
```diff
@@ -7,7 +7,6 @@ import rl "github.com/gen2brain/raylib-go/raylib"
 // Define desktop values
 var WindowGridWidth int = 80
 var WindowGridHeight int = 50
-var Scale int = 2
 
 func (game *Game) run() {
        for !rl.WindowShouldClose() {
```
Do the same thing in `web_env.go`.

Next, any time you see a reference to Scale, simply remove it. Most references are using the scale as a multiplyer, but we do pass the scale into the drawable entity class for rendering purposes. After you've cleaned things up, the following diffs should be present:
**drawable_entity.go**
```diff
@@ -13,22 +13,20 @@ type DrawableEntity struct {
        game      *Game
        mapCoords MapCoords
        glyph     Glyph
-       scale     int
        tint      color.RGBA
 }
 
-func initDrawableEntity(g *Game, m MapCoords, gl Glyph, s int, t color.RGBA) DrawableEntity {
+func initDrawableEntity(g *Game, m MapCoords, gl Glyph, t color.RGBA) DrawableEntity {
        return DrawableEntity{
                game:      g,
                mapCoords: m,
                glyph:     gl,
-               scale:     s,
                tint:      t,
        }
 }
 
 func (de *DrawableEntity) render() {
-       RenderTileBasedGraphic(de.game, de.glyph, de.mapCoords, de.scale, de.tint)
+       RenderTileBasedGraphic(de.game, de.glyph, de.mapCoords, de.tint)
 }
 
 func (de *DrawableEntity) update() {
```

**game.go**
```diff
@@ -11,6 +11,7 @@ type Game struct {
        player                     Player
        playerInputCooldownCounter int
        gameMap                    GameMap
+       camera                     rl.Camera2D
 }
 
 func initGame() Game {
@@ -18,8 +19,14 @@ func initGame() Game {
                spritesheet:                rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
                playerInputCooldownCounter: PLAYER_INPUT_COOLDOWN,
        }
-       game.player = initPlayer(&game, MapCoords{X: 4, Y: 4}, PlayerGlyph, Scale, rl.White)
+       game.player = initPlayer(&game, MapCoords{X: 4, Y: 4}, PlayerGlyph, rl.White)
        game.gameMap = NewGameMap(&game, WindowGridWidth, WindowGridHeight)
+       game.camera = rl.Camera2D{
+               Target:   rl.Vector2{X: float32(game.player.drawableEntity.mapCoords.X * BASE_SPRITE_WIDTH), Y: float32(game.player.drawableEntity.mapCoords.Y * BASE_SPRITE_HEIGHT)},
+               Offset:   rl.Vector2{X: float32(rl.GetScreenWidth()) / 2, Y: float32(rl.GetScreenHeight()) / 2},
+               Rotation: 0,
+               Zoom:     2,
+       }
        return game
 }
 
@@ -30,8 +37,10 @@ func (g *Game) unloadGame() {
 func (g *Game) render() {
        rl.BeginDrawing()
        rl.ClearBackground(rl.Black)
+       rl.BeginMode2D(g.camera)
        g.gameMap.render()
        g.player.render()
+       rl.EndMode2D()
        rl.EndDrawing()
 }
 
@@ -39,6 +48,9 @@ func (g *Game) update() {
        // Update the player
        g.player.update()
 
+       // Update the camera
+       g.camera.Target = rl.Vector2{X: float32(g.player.drawableEntity.mapCoords.X * BASE_SPRITE_WIDTH), Y: float32(g.player.drawableEntity.mapCoords.Y * BASE_SPRITE_HEIGHT)}
+
        // Update the cooldown timer
        g.playerInputCooldownCounter = max(0, g.playerInputCooldownCounter-1)
 }
```

**game_map.go**
```diff
@@ -46,6 +46,6 @@ func (g GameMap) IsInBounds(coords MapCoords) bool {
 
 func (g GameMap) render() {
        for index, tile := range g.Tiles {
-               RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, g.IndexToCoord(index), Scale, tile.DarkGraphic.FGColor)
+               RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, g.IndexToCoord(index), tile.DarkGraphic.FGColor)
        }
 }
```

**main.go**
```diff
@@ -3,7 +3,7 @@ package main
 import rl "github.com/gen2brain/raylib-go/raylib"
 
 func main() {
-       rl.InitWindow(int32(WindowGridWidth*Scale*BASE_SPRITE_WIDTH), int32(WindowGridHeight*Scale*BASE_SPRITE_HEIGHT), "Hello World")
+       rl.InitWindow(int32(WindowGridWidth*BASE_SPRITE_WIDTH), int32(WindowGridHeight*BASE_SPRITE_HEIGHT), "Hello World")
        rl.InitAudioDevice()
        rl.SetTargetFPS(60)
```

**player.go**
```diff
@@ -8,10 +8,10 @@ type Player struct {
        movementActionSet map[MovementAction]bool
 }
 
-func initPlayer(g *Game, m MapCoords, gl Glyph, s int, t color.RGBA) Player {
+func initPlayer(g *Game, m MapCoords, gl Glyph, t color.RGBA) Player {
        return Player{
                game:              g,
-               drawableEntity:    initDrawableEntity(g, m, gl, s, t),
+               drawableEntity:    initDrawableEntity(g, m, gl, t),
                movementActionSet: map[MovementAction]bool{},
        }
 }
```

**render_utilities.go**
```diff
@@ -6,7 +6,7 @@ import (
        rl "github.com/gen2brain/raylib-go/raylib"
 )
 
-func RenderTileBasedGraphic(g *Game, gl Glyph, m MapCoords, scale int, tint color.RGBA) {
+func RenderTileBasedGraphic(g *Game, gl Glyph, m MapCoords, tint color.RGBA) {
        rl.DrawTexturePro(
                g.spritesheet,
                rl.NewRectangle(
@@ -16,10 +16,10 @@ func RenderTileBasedGraphic(g *Game, gl Glyph, m MapCoords, scale int, tint colo
                        float32(BASE_SPRITE_HEIGHT),
                ),
                rl.NewRectangle(
-                       float32(m.X*scale*BASE_SPRITE_WIDTH),
-                       float32(m.Y*scale*BASE_SPRITE_HEIGHT),
-                       float32(BASE_SPRITE_WIDTH*scale),
-                       float32(BASE_SPRITE_HEIGHT*scale),
+                       float32(m.X*BASE_SPRITE_WIDTH),
+                       float32(m.Y*BASE_SPRITE_HEIGHT),
+                       float32(BASE_SPRITE_WIDTH),
+                       float32(BASE_SPRITE_HEIGHT),
                ),
                rl.Vector2{X: 0, Y: 0},
                0,
```
With that cleanup done, if you build and run, you'll see a smaller screen and the camera centered on the player - but the player is the same size. Let's store zoom in a variable (and not a hardcoded value), like so in `game.go`:
```diff
@@ -6,6 +6,8 @@ import (
 
 const PLAYER_INPUT_COOLDOWN int = 6
 
+var cameraZoom float32 = 2
+
 type Game struct {
        spritesheet                rl.Texture2D
        player                     Player
@@ -25,7 +27,7 @@ func initGame() Game {
                Target:   rl.Vector2{X: float32(game.player.drawableEntity.mapCoords.X * BASE_SPRITE_WIDTH), Y: float32(game.player.drawableEntity.mapCoords.Y * BASE_SPRITE_HEIGHT)},
                Offset:   rl.Vector2{X: float32(rl.GetScreenWidth()) / 2, Y: float32(rl.GetScreenHeight()) / 2},
                Rotation: 0,
-               Zoom:     2,
+               Zoom:     cameraZoom,
        }
        return game
 }
```
You'll also notice that we have a kind of clunky translation from player world space to the camera target. Let's create a helper function to return that information instead, and then call the helper function when needed. The change should look like this in `game.go`
```diff
@@ -24,7 +24,7 @@ func initGame() Game {
        game.player = initPlayer(&game, MapCoords{X: 4, Y: 4}, PlayerGlyph, rl.White)
        game.gameMap = NewGameMap(&game, WindowGridWidth, WindowGridHeight)
        game.camera = rl.Camera2D{
-               Target:   rl.Vector2{X: float32(game.player.drawableEntity.mapCoords.X * BASE_SPRITE_WIDTH), Y: float32(game.player.drawableEntity.mapCoords.Y * BASE_SPRITE_HEIGHT)},
+               Target:   game.getCameraTarget(),
                Offset:   rl.Vector2{X: float32(rl.GetScreenWidth()) / 2, Y: float32(rl.GetScreenHeight()) / 2},
                Rotation: 0,
                Zoom:     cameraZoom,
@@ -51,7 +51,7 @@ func (g *Game) update() {
        g.player.update()
 
        // Update the camera
-       g.camera.Target = rl.Vector2{X: float32(g.player.drawableEntity.mapCoords.X * BASE_SPRITE_WIDTH), Y: float32(g.player.drawableEntity.mapCoords.Y * BASE_SPRITE_HEIGHT)}
+       g.camera.Target = g.getCameraTarget()
 
        // Update the cooldown timer
        g.playerInputCooldownCounter = max(0, g.playerInputCooldownCounter-1)
@@ -74,3 +74,7 @@ func (g *Game) handleInput() {
        }
 
 }
+
+func (g *Game) getCameraTarget() rl.Vector2 {
+       return rl.Vector2{X: float32(g.player.drawableEntity.mapCoords.X * BASE_SPRITE_WIDTH), Y: float32(g.player.drawableEntity.mapCoords.Y * BASE_SPRITE_HEIGHT)}
+}
```

The last thing we want to do is to initialize the window size so that it's decoupled from the game size, and rename the grid height variables to clarify that they are _not_ tied to the window size. First, in `desktop_env.go` and `web_env.go`, rename `WindowGridWidth` to `GridWidth`, and `WindowGridHeight` to `GridHeight`. Then, create two new variables in both `env.go` files - one will be called `WindowWidth` and the other `WindowHeight`. Set the width to 
`2 * GridWidth * BASE_SPRITE_WIDTH` and the height to `2 * GridHeight * BASE_SPRITE_HEIGHT`. This is what the `desktop_env.go` diff looks like (`web_env.go` should look the same):
```diff
@@ -5,8 +5,10 @@ package main
 import rl "github.com/gen2brain/raylib-go/raylib"
 
 // Define desktop values
-var WindowGridWidth int = 80
-var WindowGridHeight int = 50
+var GridWidth int = 80
+var GridHeight int = 50
+var WindowWidth int = 2 * GridWidth * BASE_SPRITE_WIDTH
+var WindowHeight int = 2 * GridHeight * BASE_SPRITE_HEIGHT
 
 func (game *Game) run() {
        for !rl.WindowShouldClose() {
```

Finally, update `main.go` to use the window height when initializing the window:
```diff
@@ -3,7 +3,7 @@ package main
 import rl "github.com/gen2brain/raylib-go/raylib"
 
 func main() {
-       rl.InitWindow(int32(WindowGridWidth*BASE_SPRITE_WIDTH), int32(WindowGridHeight*BASE_SPRITE_HEIGHT), "Hello World")
+       rl.InitWindow(int32(WindowWidth), int32(WindowHeight), "Hello World")
        rl.InitAudioDevice()
        rl.SetTargetFPS(60)
```

Now, when you build and run, the screen will be back to its normal size, we'll still have the 'zoomed' effect, and we'll have decoupled the grid size (representing the game world) from the window size (which is the 'viewport' we have for the game)!

## Wrapping Up
So even with us starting pretty far in to the corresponding libtcod "Part 2" tutorial, we ended up accomplishing a lot. At this point, we have tile entities that are being rendered in their own tints, and walls block the player. We also did some refactoring to make rendering future tiles and entities easier, added a camera that will allow us to create bigger maps, and have the foundation for a more interesting level - which will be the focus of part 3!