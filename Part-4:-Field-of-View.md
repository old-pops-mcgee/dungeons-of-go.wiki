Welcome to Part 4! This section will introduce the field of view concept, giving our player a 'fog of war' when exploring a dungeon.

## A quick environment fix
Before we jump into FOV, a minor change for environment-specific behavior. When testing out the result of Part 3 on the web, I discovered that the player moved a lot slower than when I was running the game in my local environment. Since we're arbitrarily throttling the player input to give them time to react, I moved the 'player input cooldown' out of `game.go` and into the two environment files. This looks like the following:
**desktop_env.go**
```diff
@@ -10,6 +10,8 @@ var GridHeight int = 50
 var WindowWidth int = 2 * GridWidth * BASE_SPRITE_WIDTH
 var WindowHeight int = 2 * GridHeight * BASE_SPRITE_HEIGHT
 
+const PLAYER_INPUT_COOLDOWN int = 8
+
 func (game *Game) run() {
        for !rl.WindowShouldClose() {
                game.handleInput()
```

**web_env.go**
```diff
@@ -16,6 +16,8 @@ var GridHeight int = 50
 var WindowWidth int = 2 * GridWidth * BASE_SPRITE_WIDTH
 var WindowHeight int = 2 * GridHeight * BASE_SPRITE_HEIGHT
 
+const PLAYER_INPUT_COOLDOWN int = 1
+
 func init() {
        rl.AddFileSystem(ASSETS)
 }
```

**game.go**
```diff
@@ -4,8 +4,6 @@ import (
        rl "github.com/gen2brain/raylib-go/raylib"
 )
 
-const PLAYER_INPUT_COOLDOWN int = 6
-
 var cameraZoom float32 = 2
 
 var roomMaxSize int = 10
```

With this change, the web build is a bit snappier. Obviously, these values can be tweaked to personal preference - the main takeaway here is that the cooldown likely should differ between desktop and web environments.

Additionally, with the camera changes made in Part 2, the viewport size is too large at this point. The WindowWidth and WindowHeight variables were scaled down by a factor of 2 (i.e. removing the `2*` from the definitions in `web_env.go`) to accommodate the web portal size. A reminder - the latest state of the game can be played on the web at https://oldpopsmcgeegaming.itch.io/dungeons-of-go ! I also bumped down the desktop window size by a factor of 2, as developing on a monitor was fine but developing on a laptop led to the window being too large.

## Defining visible and explored tiles
We'll start by defining two new concepts - visible and explored tiles. Up until now, every tile has just existed, and we've rendered it every frame. However, we'll want a way to track whether a tile is currently visible, if a tile used to be visible but isn't now (i.e. "explored"), and all other tiles (which should be hidden completely). You'll see shortly that visible tiles will be handled for us as part of our FOV implementation - but explored tiles we'll need to track ourselves.

In `game.go`, add the following:
```diff
@@ -7,10 +7,12 @@ import (
 )
 
 type GameMap struct {
-       game   *Game
-       Tiles  []Tile
-       Width  int
-       Height int
+       game          *Game
+       Tiles         []Tile
+       ExploredTiles []bool
+       Width         int
+       Height        int
 }
 
 func NewGameMap(g *Game, width int, height int) GameMap {
@@ -20,6 +22,8 @@ func NewGameMap(g *Game, width int, height int) GameMap {
                Height: height,
        }
        gameMap.Tiles = slices.Repeat([]Tile{Wall}, width*height)
+       gameMap.ExploredTiles = slices.Repeat([]bool{false}, width*height)
        return gameMap
 }
```

This will let us track all the tiles that are explored, using the same index values we'd use to define the tiles. Next, let's add in a means of visually distinguishing between explored tiles (visible at some point) from visible tiles (currently visible). We'll start by defining a new 'light graphic' field on tiles, which will represent the tiles when they're lit up. In `tiles.go`:
```diff
@@ -13,20 +13,32 @@ type TileGraphic struct {
 }
 
 type Tile struct {
-       Walkable    bool
-       Transparent bool
-       DarkGraphic TileGraphic
+       Walkable     bool
+       Transparent  bool
+       DarkGraphic  TileGraphic
+       LightGraphic TileGraphic
 }
 
-func NewTile(walkable bool, transparent bool, darkGraphic TileGraphic) Tile {
+func NewTile(walkable bool, transparent bool, darkGraphic TileGraphic, lightGraphic TileGraphi
c) Tile {
        return Tile{
-               Walkable:    walkable,
-               Transparent: transparent,
-               DarkGraphic: darkGraphic,
+               Walkable:     walkable,
+               Transparent:  transparent,
+               DarkGraphic:  darkGraphic,
+               LightGraphic: lightGraphic,
        }
 }
 
 /* Tile types */
-var Floor Tile = NewTile(true, true, TileGraphic{TileGlyph: FloorGlyph, FGColor: rl.Gray, BGCo
lor: rl.Black})
+var Floor Tile = NewTile(
+       true,
+       true,
+       TileGraphic{TileGlyph: FloorGlyph, FGColor: rl.Gray, BGColor: rl.Black},
+       TileGraphic{TileGlyph: FloorGlyph, FGColor: rl.LightGray, BGColor: rl.DarkGray},
+)
 
-var Wall Tile = NewTile(false, false, TileGraphic{TileGlyph: WallGlyph, FGColor: rl.Brown, BGC
olor: rl.Black})
+var Wall Tile = NewTile(
+       false,
+       false,
+       TileGraphic{TileGlyph: WallGlyph, FGColor: rl.DarkBrown, BGColor: rl.Black},
+       TileGraphic{TileGlyph: WallGlyph, FGColor: rl.Brown, BGColor: rl.DarkGray},
+)
```

At this point, we have the pieces in place to leverage a FOV algorithm and render the tiles appropriately. But, similar to us having no line algorithm, we don't have a built-in FOV algorithm provided by Raylib. Unlike rolling our own line algorithm, we'll be leveraging a pre-built FOV algorithm library specifically for grid-based games.

## Adding support for a FOV algorithm
In order to support FOV here when we don't have a built in FOV algorithm, we'll be taking advantage of https://github.com/norendren/go-fov. We'll start by adding the import to `game.go`, and adding the fov view object to our game:
```diff
@@ -2,6 +2,7 @@ package main
 
 import (
        rl "github.com/gen2brain/raylib-go/raylib"
+       fov "github.com/norendren/go-fov/fov"
 )
 
 var cameraZoom float32 = 2
@@ -16,6 +17,7 @@ type Game struct {
        playerInputCooldownCounter int
        gameMap                    GameMap
        camera                     rl.Camera2D
+       FOVCalc                    *fov.View
 }
 
 func initGame() Game {
@@ -32,6 +34,7 @@ func initGame() Game {
                Rotation: 0,
                Zoom:     cameraZoom,
        }
+       game.FOVCalc = fov.New()
        return game
 }
```
The first time you're adding the package to your program, you'll need to run `go get` to ensure the package is installed (using an IDE like VSCode, this will be a 'quick fix' suggestion).

With the FOV calculator in place, we'll need to make a few tweaks to our game map code to ensure it's compatible with the library. Using the instructions in the FOV readme, we can see that there are three things required:
* An instance of the View struct (what we've just added)
* A call to `Compute()` every time the position is updated for the player (we'll add that in a moment)
* A map that implements the `GridMap` interface - which includes `InBounds` and `IsOpaque`

The interface implementation is the missing piece in the map implementation, but this is an easy fix. We'll start with the `InBounds` function - you'll possibly have already noticed that we have essentially the same function already, called `IsInBounds`. However, instead of taking in x and y directly, we're currently taking in a Vector2 object. Let's adjust that now. First, in `game_map.go`:
```diff
@@ -38,8 +38,8 @@ func (g *GameMap) IndexToCoord(index int) rl.Vector2 {
        }
 }
 
-func (g *GameMap) IsInBounds(coords rl.Vector2) bool {
-       return coords.X >= 0 && coords.X < float32(g.Width) && coords.Y >= 0 && coords.Y < float32(g.Height)
+func (g *GameMap) InBounds(X, Y int) bool {
+       return X >= 0 && X < g.Width && Y >= 0 && Y < g.Height
 }
 
 func (g *GameMap) render() {
```

There's currently only one caller, in `player.go` - let's update that now:
```diff
@@ -53,7 +53,7 @@ func (p *Player) update() {
 
 func (p *Player) isValidMovementTarget(targetCoords rl.Vector2) bool {
        // Validate the target position is in bounds
-       if !p.game.gameMap.IsInBounds(targetCoords) {
+       if !p.game.gameMap.InBounds(int(targetCoords.X), int(targetCoords.Y)) {
                return false
        }
```

Now, for the implementation of `IsOpaque` - here, we're going to take the coordinates, define the tile index from the coordinates, and check the `Transparent` property. In `game_map.go`:
```diff
@@ -42,6 +42,10 @@ func (g *GameMap) InBounds(X, Y int) bool {
        return X >= 0 && X < g.Width && Y >= 0 && Y < g.Height
 }
 
+func (g *GameMap) IsOpaque(X, Y int) bool {
+       return !g.Tiles[g.CoordToIndex(rl.Vector2{X: float32(X), Y: float32(Y)})].Transparent
+}
+
 func (g *GameMap) render() {
        for index, tile := range g.Tiles {
                RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, g.IndexToCoord(index), tile.DarkGraphic.FGColor)
```

With these functions in place, we can now implement the 'update' component by updating the view every time the player position updates. We'll add the view radius to the player object first, in `player.go`:
```diff
@@ -8,6 +8,7 @@ import (
 
 type Player struct {
        game              *Game
+       viewRadius        int
        drawableEntity    DrawableEntity
        movementActionSet map[MovementAction]bool
 }
@@ -15,6 +16,7 @@ type Player struct {
 func initPlayer(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) Player {
        return Player{
                game:              g,
+               viewRadius:        6,
                drawableEntity:    initDrawableEntity(g, m, gl, t),
                movementActionSet: map[MovementAction]bool{},
        }
```

Then, we'll update the fov in `game.go`:
```diff
@@ -56,6 +56,9 @@ func (g *Game) update() {
        // Update the player
        g.player.update()
 
+       // Update the FOV
+       g.FOVCalc.Compute(&g.gameMap, int(g.player.drawableEntity.mapCoords.X), int(g.player.drawableEntity.mapCoords.Y), g.player.viewRadius)
+
        // Update the camera
        g.camera.Target = g.getCameraTarget()
```

Now, we've got the current visibility being calculated every frame, with minimal changes to the map and player code. The last part is to leverage the FOV to handle the draw code!

## Updating rendering
Thanks to the FOV implementation and our explored tiles list, rendering the tiles is actually quite straightforward - we just need to update the game map's render function to distinguish between visible and explored tiles. If neither of those conditions are met, we'll just not render the tile - meaning the background color is being rendered instead. In `game_map.go`, add the following:
```diff
@@ -48,6 +48,12 @@ func (g *GameMap) IsOpaque(X, Y int) bool {
 
 func (g *GameMap) render() {
        for index, tile := range g.Tiles {
-               RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, g.IndexToCoord(index), tile.DarkGraphic.FGColor)
+               mapCoords := g.IndexToCoord(index)
+               if g.game.FOVCalc.IsVisible(int(mapCoords.X), int(mapCoords.Y)) {
+                       RenderTileBasedGraphic(g.game, tile.LightGraphic.TileGlyph, mapCoords, tile.LightGraphic.FGColor)
+                       g.ExploredTiles[index] = true
+               } else if g.ExploredTiles[index] {
+                       RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, mapCoords, tile.DarkGraphic.FGColor)
+               }
        }
 }
```
If you build and run the app now, you'll see the FOV in all it's glory! 

## Wrapping up
That's about all there is to adding a field of view. In the next section, we'll start populating the map with enemies and set out the foundation for a combat system!