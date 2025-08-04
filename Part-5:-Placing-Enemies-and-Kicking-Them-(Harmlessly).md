Welcome to Part 5 of the Dungeons of Go Tutorial! In this section, we'll be beginning to populate our dungeon level with enemies to attack - while we won't actual get to deal out any damage, we'll have a foundation for our combat that we can leverage in future sections.

## Improving performance
Before we dive in to adding entities, there is some cleanup we can do in order to improve our performance. You may have noticed, when running this locally or running the web build, that the game's performance is wildly different now that we aren't rendering every tile. Especially on web, where the cool down timer was basically non-existent. The problem here was that we were rendering _every tile_ on the game, regardless of whether or not it was actually in view of the camera.

Prior to our FOV change, that meant we were making 4000 texture draws per frame - even though Raylib will batch draw calls together (assuming they're all made between the beginning and end of drawing mode), that's still a lot of textures to draw. The web assembly build is more susceptible to performance hits from this than the desktop build (especially one run on a modern machine), but in general we want to be smarter about how we handle rendering calls. With the FOV change, we got some improvement for free - we only render visible or explored tiles.

However, when running this on the web, you're likely to notice a pretty significant drop in performance as more of the map gets explored. As a quick test, I added an FPS counter (`rl.DrawFPS(0, 0)` to draw a counter in the top-left corner), and observed the framerate drop from 59 FPS down to 27 FPS just by exploring a map. If we want larger maps or more entities on screen, this is going to get even worse. So, we want to ensure that we're only attempting to draw tiles if the tiles are actually visible on the screen - with our zoomed in window and a standard 80 by 50 grid, we'd be able to cut down our draw calls by a factor of four (assuming every space on screen was being rendered, we'd have a 40 x 25 grid because of the 2x zoom); in reality, there will be even fewer calls as not every spot is likely to be rendered. 

While it might seem that this could remove the cooldown timer, we do want to keep the timer to allow for input processing to happen more frequently. If we we removed the cooldown timer and capped framerate to provide the same kind of movement speed we're seeing right now, the FPS would be capped at 8 (60 FPS with a cooldown timer of 8 means 7.5 render calls per second, so ~8 FPS from a render perspective). But that would also mean that the main game loop would only run 8 times per second - and this would lead to situations where the input polling lags. 

To address this, we're going to update `game.go` to store the input cooldown const (to keep consistent behavior between web and desktop):
```diff
@@ -5,6 +5,8 @@ import (
        fov "github.com/norendren/go-fov/fov"
 )
 
+const PLAYER_INPUT_COOLDOWN int = 4
+
 var cameraZoom float32 = 2
 
 var roomMaxSize int = 10
```

and remove it from the env files (below, we have `desktop_env.go` - do the same to the web build):
```diff
@@ -10,8 +10,6 @@ var GridHeight int = 50
 var WindowWidth int = GridWidth * BASE_SPRITE_WIDTH
 var WindowHeight int = GridHeight * BASE_SPRITE_HEIGHT
 
-const PLAYER_INPUT_COOLDOWN int = 8
-
 func (game *Game) run() {
        for !rl.WindowShouldClose() {
                game.handleInput()
```

You'll notice that the cooldown is set to 4 instead of 8. While we're keeping a higher framerate to eliminate stutter in input processing, we still want to process an update slow enough to give the player time to react and not overshoot their target. Since the game is turnbased and shouldn't require real-time reaction, we'll be setting the target FPS to 30, and the cooldown timer to 4. This gives us the same update rate, but doesn't stress the system as much (running 30 loops per second instead of 60). So in `main.go`, update the framerate:
```diff
@@ -5,7 +5,7 @@ import rl "github.com/gen2brain/raylib-go/raylib"
 func main() {
        rl.InitWindow(int32(WindowWidth), int32(WindowHeight), "Hello World")
        rl.InitAudioDevice()
-       rl.SetTargetFPS(60)
+       rl.SetTargetFPS(30)
 
        game := initGame()
```

This may work fine for desktop builds, but an FPS of 30 for the web is still going to exhibit some problems. So we also want to _only_ render textures that are currently in the camera's viewport. If we view the player as the center of the viewport, then a tile that is more than 0.5*viewport width away from the player horizontally (or 0.5*viewport height vertically) is outside the scope of the camera and does not need to be rendered. So in `game_map.go`, let's update the render function:
```diff
@@ -1,6 +1,7 @@
 package main
 
 import (
+       "math"
        "slices"
 
        rl "github.com/gen2brain/raylib-go/raylib"
@@ -47,13 +48,20 @@ func (g *GameMap) IsOpaque(X, Y int) bool {
 }
 
 func (g *GameMap) render() {
+       playerCoords := g.game.player.drawableEntity.mapCoords
+       viewportWidthBuffer := float64(1 + float32(GridWidth)/(2*g.game.camera.Zoom))
+       viewportHeightBuffer := float64(1 + float32(GridHeight)/(2*g.game.camera.Zoom))
+
        for index, tile := range g.Tiles {
                mapCoords := g.IndexToCoord(index)
-               if g.game.FOVCalc.IsVisible(int(mapCoords.X), int(mapCoords.Y)) {
-                       RenderTileBasedGraphic(g.game, tile.LightGraphic.TileGlyph, mapCoords, tile.LightGraphic.FGColor)
-                       g.ExploredTiles[index] = true
-               } else if g.ExploredTiles[index] {
-                       RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, mapCoords, tile.DarkGraphic.FGColor)
+
+               if math.Abs(float64(playerCoords.X-mapCoords.X)) <= viewportWidthBuffer && math.Abs(float64(playerCoords.Y-mapCoords.Y)) <= viewportHeightBuffer {
+                       if g.game.FOVCalc.IsVisible(int(mapCoords.X), int(mapCoords.Y)) {
+                               RenderTileBasedGraphic(g.game, tile.LightGraphic.TileGlyph, mapCoords, tile.LightGraphic.FGColor)
+                               g.ExploredTiles[index] = true
+                       } else if g.ExploredTiles[index] {
+                               RenderTileBasedGraphic(g.game, tile.DarkGraphic.TileGlyph, mapCoords, tile.DarkGraphic.FGColor)
+                       }
                }
        }
 }
```

The main takeaway here is the viewport calculation. We know that without any zoom, the window size is `(GridWidth*BASE_PIXEL_WIDTH)` x `(GridHeight*BASE_PIXEL_HEIGHT)`. Since we're processing the tile map coordinates (which are of the format x,y and based on grid position), we can say that the default window is GridWidth x GridHeight. Our buffer only needs to be half of that (remember, we want to know if the tile is more than half the directional buffer away), so the buffer width with no zoom would be GridWidth/2 * GridHeight/2 . However, we _are_ zoomed in, so we want to further reduce the scope of the buffer - hence GridWidth/(2*zoom) x GridHeight/(2*zoom). You'll notice we added 1 to this calculation - this adds one extra character worth of buffer before we stop rendering. It's not _as_ performant, but also ensures that if the camera update is processed before we render the next layer of tiles, we won't run into a situation where the newest layer of tiles on a move get processed _after_ the camera moves.

If you build and run this now, things will look the same - if you ran this on web, you'd probably notice the performance is a bit better (or at least more consistent). However, if you move too far away, you'll see the tiles stop getting rendered. Why is that? While I encourage you the reader to do some debugging of this issue, if you get stuck (or just want to move on), here's the solution:

The player object on the game is a value copy and not a pointer to the object. This means that when the player position is updated, that updated value isn't visible in this function - we're getting a copy of the values of the player struct in the game struct, which means the player coordinates are static. This is an easy fix, however. In `game.go`, make the player object in the game struct a pointer _to_ a player
```diff
@@ -13,7 +13,7 @@ var maxRooms int = 30
 
 type Game struct {
        spritesheet rl.Texture2D
-       player      Player
+       player      *Player
        gameMap     GameMap
        camera      rl.Camera2D
        FOVCalc     *fov.View
```

Then, update the `player.go` to have initPlayer return a pointer _to_ a player:
```diff
@@ -13,8 +13,8 @@ type Player struct {
        movementActionSet map[MovementAction]bool
 }
 
-func initPlayer(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) Player {
-       return Player{
+func initPlayer(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) *Player {
+       return &Player{
                game:              g,
                viewRadius:        6,
                drawableEntity:    initDrawableEntity(g, m, gl, t),
```

Now, if you build and run the app again, you'll no longer see the tiles stop rendering. If you were to add in a `DrawFPS` call and test performance again, you should see a pretty consistent FPS at ~30FPS. This is smooth enough for our purposes, and should lead to a relatively stable experience for the player.

This is where we'll call it as far as performance improvements go. There's likely way more tuning and polishing that could happen, but for now we have a more consistently performant web app and far fewer render calls happening.

## Keeping Track of Enemies
Now, we can move on to placing enemies. The libtcod tutorial does some cleanup work that we don't need to tackle (as we were only drawing the player), and I think it makes more sense for the singular player object to be handled explicitly, instead of as one of a grouping of entities. However, the player logic already maps to the movement logic, so we'll just make the player a specifically named entity and refactor the player logic to instead be entity logic. First, rename `player.go` to `entity.go`. Then, rename the `Player` struct to `Entity`, and `initPlayer` to `initEntity`. Update the receivers on the  functions to be `e *Entity` instead of `p *Player`. The refactor should impact two files - `entity.go` will look as follows post-refactor:
```
package main

import (
	"image/color"

	rl "github.com/gen2brain/raylib-go/raylib"
)

type Entity struct {
	game              *Game
	viewRadius        int
	drawableEntity    DrawableEntity
	movementActionSet map[MovementAction]bool
}

func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) *Entity {
	return &Entity{
		game:              g,
		viewRadius:        6,
		drawableEntity:    initDrawableEntity(g, m, gl, t),
		movementActionSet: map[MovementAction]bool{},
	}
}

func (e *Entity) render() {
	e.drawableEntity.render()
}

func (e *Entity) update() {
	var movementDelta MovementDelta

	// Process movements from each movement action
	for movement := range e.movementActionSet {
		tempMovementDelta := MOVEMENT_DELTAS[movement]
		movementDelta.dx += tempMovementDelta.dx
		movementDelta.dy += tempMovementDelta.dy

		// Clear the movement from the action set
		delete(e.movementActionSet, movement)
	}

	// Clamp the movement deltas to ensure we don't process to big a step
	movementDelta.dx = int(rl.Clamp(float32(movementDelta.dx), -1, 1))
	movementDelta.dy = int(rl.Clamp(float32(movementDelta.dy), -1, 1))

	// Find the target coordinates
	targetCoords := e.drawableEntity.mapCoords
	targetCoords.X += float32(movementDelta.dx)
	targetCoords.Y += float32(movementDelta.dy)

	if e.isValidMovementTarget(targetCoords) {
		e.drawableEntity.mapCoords = targetCoords
	}
}

func (e *Entity) isValidMovementTarget(targetCoords rl.Vector2) bool {
	// Validate the target position is in bounds
	if !e.game.gameMap.InBounds(int(targetCoords.X), int(targetCoords.Y)) {
		return false
	}

	// Validate the target position is walkable, assuming it's in bounds
	targetIndex := e.game.gameMap.CoordToIndex(targetCoords)
	return e.game.gameMap.Tiles[targetIndex].Walkable
}
```

There will also be a diff on `game.go`:
```diff
@@ -13,7 +13,7 @@ var maxRooms int = 30
 
 type Game struct {
        spritesheet rl.Texture2D
-       player      *Player
+       player      *Entity
        gameMap     GameMap
        camera      rl.Camera2D
        FOVCalc     *fov.View
@@ -23,7 +23,7 @@ func initGame() Game {
        game := Game{
                spritesheet: rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
        }
-       game.player = initPlayer(&game, rl.Vector2{X: 25, Y: 20}, PlayerGlyph, rl.White)
+       game.player = initEntity(&game, rl.Vector2{X: 25, Y: 20}, PlayerGlyph, rl.White)
        // This function assigns the new dungeon to the game map
        GenerateDungeon(&game, maxRooms, roomMaxSize, roomMinSize, GridWidth, GridHeight)
        game.camera = rl.Camera2D{
(END)
```

Next, let's create a list of entity objects in the game map by making the following changes to `game_map.go`:
```diff
@@ -12,6 +12,7 @@ type GameMap struct {
        Tiles         []Tile
        VisibleTiles  []bool
        ExploredTiles []bool
+       Entities      []Entity
        Width         int
        Height        int
 }
```

Then, update the `GenerateDungeon` function in `procgen.go` to take in a `maxMonsters` variable:
```diff
@@ -71,7 +71,7 @@ func GenerateTunnelIndices(g *Game, pointA rl.Vector2, pointB rl.Vector2) []int
        return indices
 }
 
-func GenerateDungeon(g *Game, maxRooms int, roomMaxSize int, roomMinSize int, mapWidth int, mapHeight int) GameMap {
+func GenerateDungeon(g *Game, maxRooms int, maxMonsters int, roomMaxSize int, roomMinSize int, mapWidth int, mapHeight int) GameMap {
        gMap := NewGameMap(g, mapWidth, mapHeight)
        g.gameMap = gMap
```

and then update the caller in `game.go` to pass in a variable:
```diff
@@ -10,6 +10,7 @@ var cameraZoom float32 = 2
 var roomMaxSize int = 10
 var roomMinSize int = 6
 var maxRooms int = 30
+var maxMonstersPerRoom = 2
 
 type Game struct {
        spritesheet rl.Texture2D
@@ -25,7 +26,7 @@ func initGame() Game {
        }
        game.player = initEntity(&game, rl.Vector2{X: 25, Y: 20}, PlayerGlyph, rl.White)
        // This function assigns the new dungeon to the game map
-       GenerateDungeon(&game, maxRooms, roomMaxSize, roomMinSize, GridWidth, GridHeight)
+       GenerateDungeon(&game, maxRooms, maxMonstersPerRoom, roomMaxSize, roomMinSize, GridWidth, GridHeight)
        game.camera = rl.Camera2D{
                Target:   game.getCameraTarget(),
                Offset:   rl.Vector2{X: float32(rl.GetScreenWidth()) / 2, Y: float32(rl.GetScreenHeight()) / 2},
```

Now, we need to randomly assign between 0 and maxMonsters to each room that's generated. But first, we need an actual monster to render! First, let's add a couple of new glyphs - we'll use 'T' for troll, and 'g' for goblin - to `glyphs.go`:
```diff
@@ -8,3 +8,7 @@ type Glyph struct {
 var PlayerGlyph Glyph = Glyph{GX: 0, GY: 4} // @
 var FloorGlyph Glyph = Glyph{GX: 14, GY: 2} // .
 var WallGlyph Glyph = Glyph{GX: 3, GY: 2}   // #
+
+// Enemy glyphs
+var TrollGlyph Glyph = Glyph{GX: 4, GY: 5}  // T
+var GoblinGlyph Glyph = Glyph{GX: 7, GY: 6} // g
```

Now, we'll need to actually place the entities. Since the entities are going to be stored in the game map object, let's add a PlaceEntities function to `game_map.go`:
```diff
@@ -2,6 +2,7 @@ package main
 
 import (
        "math"
+       "math/rand"
        "slices"
 
        rl "github.com/gen2brain/raylib-go/raylib"
@@ -47,6 +49,31 @@ func (g *GameMap) IsOpaque(X, Y int) bool {
        return !g.Tiles[g.CoordToIndex(rl.Vector2{X: float32(X), Y: float32(Y)})].Transparent
 }
 
+func (g *GameMap) PlaceEntities(r RectangularRoom, m int) {
+       numberOfMonsters := rand.Intn(m + 1)
+
+       for range numberOfMonsters {
+               entityMapCoords := rl.Vector2{
+                       X: float32(rand.Intn(int(r.BottomRight.X-1)-int(r.TopLeft.X+1)) + int(r.TopLeft.X+1)),
+                       Y: float32(rand.Intn(int(r.BottomRight.Y-1)-int(r.TopLeft.Y+1)) + int(r.TopLeft.Y+1)),
+               }
+               entityCollides := false
+               for _, e := range g.Entities {
+                       if rl.Vector2Equals(e.drawableEntity.mapCoords, entityMapCoords) {
+                               entityCollides = true
+                       }
+               }
+
+               if !entityCollides {
+                       if rand.Float32() < 0.8 {
+                               g.Entities = append(g.Entities, *initEntity(g.game, entityMapCoords, GoblinGlyph, rl.Lime))
+                       } else {
+                               g.Entities = append(g.Entities, *initEntity(g.game, entityMapCoords, TrollGlyph, rl.DarkGreen))
+                       }
+               }
+       }
+}
+
 func (g *GameMap) render() {
        playerCoords := g.game.player.drawableEntity.mapCoords
        viewportWidthBuffer := float64(1 + float32(GridWidth)/(2*g.game.camera.Zoom))
```

Finally, we can place the entities by calling this new function against the map in `procgen.go`:
```diff
@@ -106,6 +106,8 @@ func GenerateDungeon(g *Game, maxRooms int, roomMaxSize int, roomMinSize int, ma
                                }
                        }
 
+                       gMap.PlaceEntities(newRoom, maxMonsters)
+
                        roomList = append(roomList, newRoom)
                }
```

## Rendering Enemies to the Screen
In order to validate these entities are being placed, we'll need to render these entities. This is pretty straightforward, however - we already have render functionality for the entity that we're using for players! So, in `game.go`, we just need to render the entities on top of the map (but below the player) - bear in mind, we only want to render the monsters if the player can see them:
```diff
@@ -46,6 +46,9 @@ func (g *Game) render() {
        rl.ClearBackground(rl.Black)
        rl.BeginMode2D(g.camera)
        g.gameMap.render()
+       for _, e := range g.gameMap.Entities {
+               if g.FOVCalc.IsVisible(int(e.drawableEntity.mapCoords.X), int(e.drawableEntity.mapCoords.Y)) {
+			e.render()
+		}
+       }
        g.player.render()
        rl.EndMode2D()
        rl.EndDrawing()
```
Running this, you'll see ... no enemies. Similar to the player/tile rendering issue before, we need a pointer to the map and not a copy of the map. A simple fix, we make the gameMap object in the game a pointer, and update the references accordingly. In `game.go`:
```diff
@@ -15,7 +15,7 @@ var maxMonstersPerRoom = 2
 type Game struct {
        spritesheet rl.Texture2D
        player      *Entity
-       gameMap     GameMap
+       gameMap     *GameMap
        camera      rl.Camera2D
        FOVCalc     *fov.View
 }
@@ -56,7 +59,7 @@ func (g *Game) update() {
        g.player.update()
 
        // Update the FOV
-       g.FOVCalc.Compute(&g.gameMap, int(g.player.drawableEntity.mapCoords.X), int(g.player.drawableEntity.mapCoords.Y), g.player.viewRadius)
+       g.FOVCalc.Compute(g.gameMap, int(g.player.drawableEntity.mapCoords.X), int(g.player.drawableEntity.mapCoords.Y), g.player.viewRadius)
 
        // Update the camera
        g.camera.Target = g.getCameraTarget()
```

and in `procgen.go`:
```diff
@@ -73,7 +73,7 @@ func GenerateTunnelIndices(g *Game, pointA rl.Vector2, pointB rl.Vector2) []int
 
 func GenerateDungeon(g *Game, maxRooms int, maxMonsters int, roomMaxSize int, roomMinSize int, mapWidth int, mapHeight int) GameMap {
        gMap := NewGameMap(g, mapWidth, mapHeight)
-       g.gameMap = gMap
+       g.gameMap = &gMap
 
        roomList := []RectangularRoom{}
```

Now if you run the app, you see monsters! The last thing for us to do in this section it to make them interactable.

## Adding Melee Actions
First, we'll want the monsters we're displaying to actually be stable enemies - currently, the player can run through the enemies. You'll remember that we already have a means of checking whether the player can move into a tile. We can update this logic to ensure that also don't move into a square with an enemy. In `entity.go`:
```diff
@@ -59,6 +59,13 @@ func (e *Entity) isValidMovementTarget(targetCoords rl.Vector2) bool {
                return false
        }
 
+       // Validate the target position doesn't have an entity in it
+       for _, otherEntity := range e.game.gameMap.Entities {
+               if rl.Vector2Equals(targetCoords, otherEntity.drawableEntity.mapCoords) {
+                       return false
+               }
+       }
+
        // Validate the target position is walkable, assuming it's in bounds
        targetIndex := e.game.gameMap.CoordToIndex(targetCoords)
        return e.game.gameMap.Tiles[targetIndex].Walkable
```
Now that we have a means of tracking an enemy blocking the path, we'll need to process an attack against that enemy instead of moving the player into that space. We'll want to update the `isValidMovementTarget` function to instead return what kind of action we'll want to take. Let's start by adding an enum to represent the actions we could take in `entity.go`:
```diff
@@ -6,6 +6,14 @@ import (
        rl "github.com/gen2brain/raylib-go/raylib"
 )
 
+type EntityAction int
+
+const (
+       Move EntityAction = iota
+       Melee
+       Stand
+)
+
 type Entity struct {
        game              *Game
        viewRadius        int
```

We've defined an EntityAction type (which is just an alias for an int), and have set up three constants for this type. Move will represent when the player is moving, Melee when the player is attack an entity in the target square, and Stand when the player is doing nothing. With these actions in place, let's update our function and caller to make use of them. Still in `entity.go`:
```diff
@@ -1,11 +1,20 @@
 package main
 
 import (
+       "fmt"
        "image/color"
 
        rl "github.com/gen2brain/raylib-go/raylib"
 )
@@ -48,25 +57,35 @@ func (e *Entity) update() {
        targetCoords.X += float32(movementDelta.dx)
        targetCoords.Y += float32(movementDelta.dy)
 
-       if e.isValidMovementTarget(targetCoords) {
+       entityAction := e.getEntityActionForTarget(targetCoords)
+
+       switch entityAction {
+       case Stand:
+               // Do nothing
+       case Move:
                e.drawableEntity.mapCoords = targetCoords
+       case Melee:
+               fmt.Println("I'm attacking the entity!")
        }
 }
 
-func (e *Entity) isValidMovementTarget(targetCoords rl.Vector2) bool {
+func (e *Entity) getEntityActionForTarget(targetCoords rl.Vector2) EntityAction {
        // Validate the target position is in bounds
        if !e.game.gameMap.InBounds(int(targetCoords.X), int(targetCoords.Y)) {
-               return false
+               return Stand
        }
 
        // Validate the target position doesn't have an entity in it
        for _, otherEntity := range e.game.gameMap.Entities {
                if rl.Vector2Equals(targetCoords, otherEntity.drawableEntity.mapCoords) {
-                       return false
+                       return Melee
                }
        }
 
        // Validate the target position is walkable, assuming it's in bounds
        targetIndex := e.game.gameMap.CoordToIndex(targetCoords)
-       return e.game.gameMap.Tiles[targetIndex].Walkable
+       if e.game.gameMap.Tiles[targetIndex].Walkable {
+               return Move
+       }
+       return Stand
 }
```

Here, we've updated the function isValidMovementTarget (now renamed to `getEntityActionForTarget` to return the action based on whether the target is a valid place to move to and if there's an entity there or not. By default, we'll return 'Stand', although with the current implementation we shouldn't hit this branch. If we determine the target is out of bounds, we'll 'stand' since the player can't move and can't attack the target (at least for now). If there's an entity in the spot, we'll instead attack the entity. Otherwise, the space is clear and we can move in to it! We then take the decision from this function, and process the update accordingly. Stand is a no-op, Move does what we were doing before (updating the entity's coordinates) and for now Melee will emit a printed message saying we're attacking the target - nothing else will happen to the target in this part.

The final part here will be to allow for enemy turns - we won't do anything besides print a message here, but we'll eventually let the enemies do the same actions that the player can. Let's add that stub in right now to `game.go`:
```diff
@@ -1,6 +1,8 @@
 package main
 
 import (
+       "fmt"
+
        rl "github.com/gen2brain/raylib-go/raylib"
        fov "github.com/norendren/go-fov/fov"
 )
@@ -64,6 +66,11 @@ func (g *Game) update() {
        // Update the player
        g.player.update()
 
+       // Update the enemies
+       for i := range g.gameMap.Entities {
+               fmt.Printf("Entity %d is contemplating its turn\n", i)
+       }
+
        // Update the FOV
        g.FOVCalc.Compute(g.gameMap, int(g.player.drawableEntity.mapCoords.X), int(g.player.drawableEntity.mapCoords.Y), g.player.viewRadius)
```

If you run this now, you'll see that the enemies are 'contemplating' their turns - but they're doing it _a lot_. If we were to allow them to move, they'd be halfway across the map before the player did anything! What we want instead is for the enemies to move only after the player has pressed a button - simulating our 'turn-based' setup. One way we could go about doing this is by using a bool to indicate if the player pressed something. However, we'll eventually have other rules for button presses (pressing a button in a menu shouldn't trigger enemy movement, for example) and different states our game will be in. So, we'll keep track of the current state of the game, and use that to determine if something can be done.

Let's add another enum, representing GameState, to `game.go`, and use that to determine when we want the enemies to go; we start waiting for the player to provide input, and then we update to playing only _after_ the player has played. Then, once we process the updates, we go back to waiting for player input:
```diff
@@ -16,6 +16,13 @@ var roomMinSize int = 6
 var maxRooms int = 30
 var maxMonstersPerRoom = 2
 
+type GameState int
+
+const (
+       WaitingForInput GameState = iota
+       Playing
+)
+
 type Game struct {
        spritesheet                rl.Texture2D
        player                     *Entity
@@ -23,12 +30,14 @@ type Game struct {
        gameMap                    *GameMap
        camera                     rl.Camera2D
        FOVCalc                    *fov.View
+       state                      GameState
 }
 
 func initGame() Game {
        game := Game{
                playerInputCooldownCounter: PLAYER_INPUT_COOLDOWN,
                spritesheet:                rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
+               state:                      WaitingForInput,
        }
        game.player = initEntity(&game, rl.Vector2{X: 25, Y: 20}, PlayerGlyph, rl.White)
        // This function assigns the new dungeon to the game map
@@ -67,8 +76,10 @@ func (g *Game) update() {
        g.player.update()
 
        // Update the enemies
-       for i := range g.gameMap.Entities {
-               fmt.Printf("Entity %d is contemplating its turn\n", i)
+       if g.state == Playing {
+               for i := range g.gameMap.Entities {
+                       fmt.Printf("Entity %d is contemplating its turn\n", i)
+               }
        }
 
        // Update the FOV
@@ -79,6 +90,9 @@ func (g *Game) update() {
 
        // Update the cooldown timer
        g.playerInputCooldownCounter = max(0, g.playerInputCooldownCounter-1)
+
+       // Set the state to WaitingForInput to give player control
+       g.state = WaitingForInput
 }
 
 func (g *Game) handleInput() {
@@ -88,6 +102,7 @@ func (g *Game) handleInput() {
                        if rl.IsKeyDown(key) {
                                g.player.movementActionSet[action] = true
                                processedKey = true
+                               g.state = Playing
                        }
                }
```
Now, you'll still see the enemies contemplating when you build and run the app, but they will only contemplate once per player turn!

## Wrapping Up
At this point, we have the player moving around and interacting with enemies in a limited fashion, and we have the groundwork laid for processing enemy movement and attacks using the same framework we use for the player. In the next section, we'll leverage this to start dealing (and taking) some damage!