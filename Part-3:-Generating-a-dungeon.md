Welcome to Part 3 of the Dungeons of Go Tutorial! In this section we'll be laying the groundwork for generating interesting dungeon layouts, although the layout we implement might not be the most interesting. Dungeon generation is a pretty deep topic, with all sorts of algorithms that can be useful for creating maps ranging from the basic box and hallway maps all the way up to complex multi-faceted organic-looking structures. We're going to keep things on the easier side in this section, and hew pretty closely to the dungeon generated in the parallel libtcod tutorial.

## Carving out a room
To start with, we're going to switch up initialization of the map so that every tile is a wall, and we'll remove the 'sample wall' we had earlier to test walkability. In `game_map.go`, we'll initialize the map with only Wall glyphs:
```diff
@@ -22,10 +22,7 @@ func NewGameMap(g *Game, width int, height int) GameMap {
                Width:  width,
                Height: height,
        }
-       gameMap.Tiles = slices.Repeat([]Tile{Floor}, width*height)
-       gameMap.Tiles[5] = Wall
-       gameMap.Tiles[5+width] = Wall
-       gameMap.Tiles[5+2*width] = Wall
+       gameMap.Tiles = slices.Repeat([]Tile{Wall}, width*height)
        return gameMap
 }

Next, we'll want to start creating the components necessary to build out our map. Create a new file `procgen.go`, and add the following:
```
package main

type RectangularRoom struct {
	gMap        *GameMap
	TopLeft     MapCoords
	BottomRight MapCoords
}

func GetNewRectangularRoom(gm *GameMap, tl MapCoords, width int, height int) RectangularRoom {
	room := RectangularRoom{
		gMap:    gm,
		TopLeft: tl,
	}

	room.BottomRight = MapCoords{X: tl.X + width, Y: tl.Y + height}
	return room
}

func (r *RectangularRoom) GetCenter() MapCoords {
	return MapCoords{
		X: (r.TopLeft.X + r.BottomRight.X) / 2,
		Y: (r.TopLeft.Y + r.BottomRight.Y) / 2,
	}
}

func (r *RectangularRoom) GetInnerIndices() []int {
	indices := []int{}
	for xCoord := r.TopLeft.X + 1; xCoord < r.BottomRight.X; xCoord++ {
		for yCoord := r.TopLeft.Y + 1; yCoord < r.BottomRight.Y; yCoord++ {
			indices = append(indices, r.gMap.CoordToIndex(MapCoords{X: xCoord, Y: yCoord}))
		}
	}
	return indices
}
```

This should look very similar to the libtcod tutorial - however, instead of including an 'inner' property that returns a list of x and y positions as a tuple of slices, I've opted to create the `GetInnerIndices` function. The purpose of the inner property was to define the area that needs to be 'carved out'. Since the tiles in our game map will be represented as a 1D array of tile objects, having the indices that we care about is more useful for our purposes.

Next, let's add a simple dungeon generation function to carve out a couple of rooms in the map:
```diff
@@ -32,3 +32,20 @@ func (r *RectangularRoom) GetInnerIndices() []int {
        }
        return indices
 }
+
+func GenerateDungeon(g *Game, mapWidth int, mapHeight int) GameMap {
+       gMap := NewGameMap(g, mapWidth, mapHeight)
+
+       r1 := GetNewRectangularRoom(&gMap, MapCoords{X: 20, Y: 15}, 10, 15)
+       r2 := GetNewRectangularRoom(&gMap, MapCoords{X: 35, Y: 15}, 10, 15)
+
+       for _, tileIndex := range r1.GetInnerIndices() {
+               gMap.Tiles[tileIndex] = Floor
+       }
+
+       for _, tileIndex := range r2.GetInnerIndices() {
+               gMap.Tiles[tileIndex] = Floor
+       }
+
+       return gMap
+}
```

Next, we can call this `GenerateDungeon` function instead to initialize our game's game map in `game.go`. We'll also move our player so they start inside a room, and not wedged in a wall:
```diff
@@ -21,8 +21,8 @@ func initGame() Game {
                spritesheet:                rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
                playerInputCooldownCounter: PLAYER_INPUT_COOLDOWN,
        }
-       game.player = initPlayer(&game, MapCoords{X: 4, Y: 4}, PlayerGlyph, rl.White)
-       game.gameMap = NewGameMap(&game, GridWidth, GridHeight)
+       game.player = initPlayer(&game, MapCoords{X: 25, Y: 20}, PlayerGlyph, rl.White)
+       game.gameMap = GenerateDungeon(&game, GridWidth, GridHeight)
        game.camera = rl.Camera2D{
                Target:   game.getCameraTarget(),
                Offset:   rl.Vector2{X: float32(rl.GetScreenWidth()) / 2, Y: float32(rl.GetScreenHeight()) / 2},
```
Now that we have rooms, how can our player move _between_ them? We'll want to be able to tunnel between two rooms - or more generally, between two points on the map.

## Connecting rooms with tunnels
While tcod has a handy line of sight function to easily generate the tunnel coordinates, we don't have access to that easily. This is not going to be the last time that we run into this problem; it's one of the biggest drawbacks of implementing this using a general game framework. So let's create a new file called `algorithms.go` to implement these 'missing' algorithms, starting with the algorithm that is used to generate the tunnels - Bresenham's line algorithm.

Before we jump into that, though, we need to first fix something that might have seemed a bit more annoying with map generation - we're using a `MapCoords` struct that functionally is the same as the built in Raylib Vector2 struct. So let's first remove MapCoords struct references, and replace them with rl.Vector2 references. The cleanup is primarily three steps:
1. Remove the definition of MapCoords
2. Replace any (now errored) MapCoords reference with the Vector2 reference
3. Handle type conversion errors - MapCoords used ints, while vector2 uses float32 types

Below are the diffs that are generated as part of this cleanup:
**drawable_entity.go**
```diff
@@ -11,12 +11,12 @@ const BASE_SPRITE_HEIGHT int = 16
 
 type DrawableEntity struct {
        game      *Game
-       mapCoords MapCoords
+       mapCoords rl.Vector2
        glyph     Glyph
        tint      color.RGBA
 }
 
-func initDrawableEntity(g *Game, m MapCoords, gl Glyph, t color.RGBA) DrawableEntity {
+func initDrawableEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) DrawableEntity {
        return DrawableEntity{
                game:      g,
                mapCoords: m,
@@ -31,6 +31,6 @@ func (de *DrawableEntity) render() {
 
 func (de *DrawableEntity) update() {
        // Clamp the player position to the screen
-       de.mapCoords.X = int(rl.Clamp(float32(de.mapCoords.X), 0, float32(GridWidth-1)))
-       de.mapCoords.Y = int(rl.Clamp(float32(de.mapCoords.Y), 0, float32(GridHeight-1)))
+       de.mapCoords.X = rl.Clamp(de.mapCoords.X, 0, float32(GridWidth-1))
+       de.mapCoords.Y = rl.Clamp(de.mapCoords.Y, 0, float32(GridHeight-1))
 }
```

**game.go**
```diff
@@ -21,7 +21,7 @@ func initGame() Game {
                spritesheet:                rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
                playerInputCooldownCounter: PLAYER_INPUT_COOLDOWN,
        }
-       game.player = initPlayer(&game, MapCoords{X: 25, Y: 20}, PlayerGlyph, rl.White)
+       game.player = initPlayer(&game, rl.Vector2{X: 25, Y: 20}, PlayerGlyph, rl.White)
        game.gameMap = GenerateDungeon(&game, GridWidth, GridHeight)
        game.camera = rl.Camera2D{
                Target:   game.getCameraTarget(),
@@ -76,5 +76,5 @@ func (g *Game) handleInput() {
 }
 
 func (g *Game) getCameraTarget() rl.Vector2 {
-       return rl.Vector2{X: float32(g.player.drawableEntity.mapCoords.X * BASE_SPRITE_WIDTH), Y: float32(g.player.drawableEntity.mapCoords.Y * BASE_SPRITE_HEIGHT)}
+       return rl.Vector2{X: g.player.drawableEntity.mapCoords.X * float32(BASE_SPRITE_WIDTH), Y: g.player.drawableEntity.mapCoords.Y * float32(BASE_SPRITE_HEIGHT)}
 }
```

**game_map.go**
```diff
@@ -2,6 +2,8 @@ package main
 
 import (
        "slices"
+
+       rl "github.com/gen2brain/raylib-go/raylib"
 )
 
 type GameMap struct {
@@ -11,11 +13,6 @@ type GameMap struct {
        Height int
 }
 
-type MapCoords struct {
-       X int
-       Y int
-}
-
 func NewGameMap(g *Game, width int, height int) GameMap {
        gameMap := GameMap{
                game:   g,
@@ -26,19 +23,19 @@ func NewGameMap(g *Game, width int, height int) GameMap {
        return gameMap
 }
 
-func (g GameMap) CoordToIndex(coords MapCoords) int {
-       return coords.Y*g.Width + coords.X
+func (g GameMap) CoordToIndex(coords rl.Vector2) int {
+       return int(coords.Y*float32(g.Width) + coords.X)
 }
 
-func (g GameMap) IndexToCoord(index int) MapCoords {
-       return MapCoords{
-               X: index % g.Width,
-               Y: index / g.Width,
+func (g GameMap) IndexToCoord(index int) rl.Vector2 {
+       return rl.Vector2{
+               X: float32(index % g.Width),
+               Y: float32(index / g.Width),
        }
 }
 
-func (g GameMap) IsInBounds(coords MapCoords) bool {
-       return coords.X >= 0 && coords.X < g.Width && coords.Y >= 0 && coords.Y < g.Height
+func (g GameMap) IsInBounds(coords rl.Vector2) bool {
+       return coords.X >= 0 && coords.X < float32(g.Width) && coords.Y >= 0 && coords.Y < float32(g.Height)
 }
 
 func (g GameMap) render() {
```

**player.go**
```diff
@@ -1,6 +1,10 @@
 package main
 
-import "image/color"
+import (
+       "image/color"
+
+       rl "github.com/gen2brain/raylib-go/raylib"
+)
 
 type Player struct {
        game              *Game
@@ -8,7 +12,7 @@ type Player struct {
        movementActionSet map[MovementAction]bool
 }
 
-func initPlayer(g *Game, m MapCoords, gl Glyph, t color.RGBA) Player {
+func initPlayer(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) Player {
        return Player{
                game:              g,
                drawableEntity:    initDrawableEntity(g, m, gl, t),
@@ -27,8 +31,8 @@ func (p *Player) update() {
 
                // Find the target coordinates
                targetCoords := p.drawableEntity.mapCoords
-               targetCoords.X += movementDelta.dx
-               targetCoords.Y += movementDelta.dy
+               targetCoords.X += float32(movementDelta.dx)
+               targetCoords.Y += float32(movementDelta.dy)
 
                if p.isValidMovementTarget(targetCoords) {
                        p.drawableEntity.mapCoords = targetCoords
@@ -39,7 +43,7 @@ func (p *Player) update() {
        }
 }
 
-func (p *Player) isValidMovementTarget(targetCoords MapCoords) bool {
+func (p *Player) isValidMovementTarget(targetCoords rl.Vector2) bool {
        // Validate the target position is in bounds
        if !p.game.gameMap.IsInBounds(targetCoords) {
                return false
```

**procgen.go**
```diff
@@ -1,23 +1,25 @@
 package main
 
+import rl "github.com/gen2brain/raylib-go/raylib"
+
 type RectangularRoom struct {
        gMap        *GameMap
-       TopLeft     MapCoords
-       BottomRight MapCoords
+       TopLeft     rl.Vector2
+       BottomRight rl.Vector2
 }
 
-func GetNewRectangularRoom(gm *GameMap, tl MapCoords, width int, height int) RectangularRoom {
+func GetNewRectangularRoom(gm *GameMap, tl rl.Vector2, width int, height int) RectangularRoom {
        room := RectangularRoom{
                gMap:    gm,
                TopLeft: tl,
        }
 
-       room.BottomRight = MapCoords{X: tl.X + width, Y: tl.Y + height}
+       room.BottomRight = rl.Vector2{X: tl.X + float32(width), Y: tl.Y + float32(height)}
        return room
 }
 
-func (r *RectangularRoom) GetCenter() MapCoords {
-       return MapCoords{
+func (r *RectangularRoom) GetCenter() rl.Vector2 {
+       return rl.Vector2{
                X: (r.TopLeft.X + r.BottomRight.X) / 2,
                Y: (r.TopLeft.Y + r.BottomRight.Y) / 2,
        }
@@ -27,17 +29,25 @@ func (r *RectangularRoom) GetInnerIndices() []int {
        indices := []int{}
        for xCoord := r.TopLeft.X + 1; xCoord < r.BottomRight.X; xCoord++ {
                for yCoord := r.TopLeft.Y + 1; yCoord < r.BottomRight.Y; yCoord++ {
-                       indices = append(indices, r.gMap.CoordToIndex(MapCoords{X: xCoord, Y: yCoord}))
+                       indices = append(indices, r.gMap.CoordToIndex(rl.Vector2{X: xCoord, Y: yCoord}))
                }
        }
        return indices
 }
 
 func GenerateDungeon(g *Game, mapWidth int, mapHeight int) GameMap {
        gMap := NewGameMap(g, mapWidth, mapHeight)
 
-       r1 := GetNewRectangularRoom(&gMap, MapCoords{X: 20, Y: 15}, 10, 15)
-       r2 := GetNewRectangularRoom(&gMap, MapCoords{X: 35, Y: 15}, 10, 15)
+       r1 := GetNewRectangularRoom(&gMap, rl.Vector2{X: 20, Y: 15}, 10, 15)
+       r2 := GetNewRectangularRoom(&gMap, rl.Vector2{X: 35, Y: 15}, 10, 15)
 
        for _, tileIndex := range r1.GetInnerIndices() {
                gMap.Tiles[tileIndex] = Floor
```

**render_utilities.go**
```diff
@@ -6,7 +6,7 @@ import (
        rl "github.com/gen2brain/raylib-go/raylib"
 )
 
-func RenderTileBasedGraphic(g *Game, gl Glyph, m MapCoords, tint color.RGBA) {
+func RenderTileBasedGraphic(g *Game, gl Glyph, m rl.Vector2, tint color.RGBA) {
        rl.DrawTexturePro(
                g.spritesheet,
                rl.NewRectangle(
@@ -16,8 +16,8 @@ func RenderTileBasedGraphic(g *Game, gl Glyph, m MapCoords, tint color.RGBA) {
                        float32(BASE_SPRITE_HEIGHT),
                ),
                rl.NewRectangle(
-                       float32(m.X*BASE_SPRITE_WIDTH),
-                       float32(m.Y*BASE_SPRITE_HEIGHT),
+                       m.X*float32(BASE_SPRITE_WIDTH),
+                       m.Y*float32(BASE_SPRITE_HEIGHT),
                        float32(BASE_SPRITE_WIDTH),
                        float32(BASE_SPRITE_HEIGHT),
                ),
```

After this refactor, build and run the game. There should be no errors, and the game will run as it did before.

Now, let's create the algorithm we'll use for tunnelling - Bresenham's Line Algorithm.The algorithm will be implemented based off the description found at https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm - specifically, the 'complete solution' that accounts for multiple octants of graphing. In a new file `algorithms.go`, add the following:
```
package main

import (
	"math"

	rl "github.com/gen2brain/raylib-go/raylib"
)

func BresenhamLine(pointA rl.Vector2, pointB rl.Vector2) []rl.Vector2 {
	outputs := []rl.Vector2{}

	plotLineLow := func(o *[]rl.Vector2, x0 float32, y0 float32, x1 float32, y1 float32) {
		dx := x1 - x0
		dy := y1 - y0
		yi := float32(1)

		if dy < 0 {
			yi = -1
			dy *= -1
		}

		d := (2 * dy) - dx
		y := y0

		for x := x0; x <= x1; x++ {
			*o = append(*o, rl.Vector2{X: x, Y: y})
			if d > 0 {
				y += yi
				d += (2 * (dy - dx))
			} else {
				d += 2 * dy
			}
		}
	}

	plotLineHigh := func(o *[]rl.Vector2, x0 float32, y0 float32, x1 float32, y1 float32) {
		dx := x1 - x0
		dy := y1 - y0
		xi := float32(1)

		if dx < 0 {
			xi = -1
			dy *= -1
		}

		d := (2 * dx) - dy
		x := x0

		for y := y0; y <= y1; y++ {
			*o = append(*o, rl.Vector2{X: x, Y: y})
			if d > 0 {
				x += xi
				d += (2 * (dx - dy))
			} else {
				d += 2 * dx
			}
		}
	}

	x0 := pointA.X
	y0 := pointA.Y
	x1 := pointB.X
	y1 := pointB.Y

	if math.Abs(float64(y1-y0)) < math.Abs(float64(x1-x0)) {
		if x0 > x1 {
			plotLineLow(&outputs, x1, y1, x0, y0)
		} else {
			plotLineLow(&outputs, x0, y0, x1, y1)
		}
	} else {
		if y0 > y1 {
			plotLineHigh(&outputs, x1, y1, x0, y0)
		} else {
			plotLineHigh(&outputs, x0, y0, x1, y1)
		}
	}

	return outputs
}
```

Now, we have an algorithm that will let us easily extract the x and y coordinates we need to use to generate a tunnel. With that in place, we can now return to our original task - generating a tunnel. Back in `procgen.go`, add the following:
```diff
@@ -36,9 +40,22 @@ func (r *RectangularRoom) GetInnerIndices() []int {
 }
 
+func GenerateTunnelIndices(g *Game, pointA rl.Vector2, pointB rl.Vector2) []int {
+       coords := []rl.Vector2{}
+       indices := []int{}
+       // Get the random corner so we can create an L-shaped tunnel
+       var corner rl.Vector2
+       if rand.Float32() < 0.5 {
+               // Move horizontally, then vertically
+               corner = rl.Vector2{X: pointB.X, Y: pointA.Y}
+       } else {
+               // Move vertically, then horizontally
+               corner = rl.Vector2{X: pointA.X, Y: pointB.Y}
+       }
+ 
+       coords = append(coords, BresenhamLine(pointA, corner)...)
+       coords = append(coords, BresenhamLine(corner, pointB)...)
+
+       for _, coord := range coords {
+               indices = append(indices, g.gameMap.CoordToIndex(coord))
+       }
+
+       return indices
+}
```

In this function, we're first determining whether we want the 'corner' to exist such that we move vertically, then horizontally, or to move horizontally and then vertically. With that in place, we can use our bresenham function implementation to extract the coordinates between the start and the corner, and then the corner and the end of the tunnel.  The final step is to then return the list of indices that represent the tiles in the tunnel, so we can go and update the map accordingly. In `procgen.go`:
```diff
@@ -74,5 +79,10 @@ func GenerateDungeon(g *Game, mapWidth int, mapHeight int) GameMap {
                gMap.Tiles[tileIndex] = Floor
        }
 
+       // Carve out tunnel between rooms
+       for _, tileIndex := range GenerateTunnelIndices(g, r1.GetCenter(), r2.GetCenter()) {
+               gMap.Tiles[tileIndex] = Floor
+       }
+
        return gMap
 }
```

If you build and run now, however, you'll see the tunnel is not in the right spot. Instead, the tunnel is up at the top. This is because the width and height are initialized to 0 on the map, and not to the values of 80 and 50. Why is that? Well, there are a couple of issues that need cleaning up here. First, we aren't actually saving the game map we've generated back to the game - so when we look to pull the indices by passing in the game, we'll find that the game's gamemap is not initialized to the right values, and the algorithm is thrown off.

If you properly intialize the map by assigning the generated game map back to the game's gameMap field, we see that the tunnel is roughly around the right height, but skewed. This has to do with the values of the 'center' of a rectangular room. If you were to debug the code and step through to the point where we derive the center, you'll notice that the center coordinate is at a 'half' value. This, in turn, leads to an issue with deriving the index to coordinate values. By flooring the center values to ensure that they are at a map coordinate (remember, the MapCoords struct essentially already did this by casting the values to ints, but Vector2 structs use float32 values), the tunnel will now be where we'd expect it to be.

Put together, the bug fixes look like this in `procgen.go`:
```diff
@@ -1,6 +1,7 @@
 package main
 
 import (
+       "math"
        "math/rand/v2"
 
        rl "github.com/gen2brain/raylib-go/raylib"
@@ -24,8 +25,8 @@ func GetNewRectangularRoom(gm *GameMap, tl rl.Vector2, width int, height int) Re
 
 func (r *RectangularRoom) GetCenter() rl.Vector2 {
        return rl.Vector2{
-               X: (r.TopLeft.X + r.BottomRight.X) / 2,
-               Y: (r.TopLeft.Y + r.BottomRight.Y) / 2,
+               X: float32(math.Floor(float64(r.TopLeft.X+r.BottomRight.X) / 2)),
+               Y: float32(math.Floor(float64(r.TopLeft.Y+r.BottomRight.Y) / 2)),
        }
 }
 
@@ -45,8 +46,10 @@ func GenerateTunnelIndices(g *Game, pointA rl.Vector2, pointB rl.Vector2) []int
        // Get the random corner so we can create an L-shaped tunnel
        var corner rl.Vector2
        if rand.Float32() < 0.5 {
+               // Move horizontally, then vertically
                corner = rl.Vector2{X: pointB.X, Y: pointA.Y}
        } else {
+               // Move vertically, then horizontally
                corner = rl.Vector2{X: pointA.X, Y: pointB.Y}
        }
 
@@ -62,10 +65,12 @@ func GenerateTunnelIndices(g *Game, pointA rl.Vector2, pointB rl.Vector2) []int
 
 func GenerateDungeon(g *Game, mapWidth int, mapHeight int) GameMap {
        gMap := NewGameMap(g, mapWidth, mapHeight)
+       g.gameMap = gMap
 
        r1 := GetNewRectangularRoom(&gMap, rl.Vector2{X: 20, Y: 15}, 10, 15)
        r2 := GetNewRectangularRoom(&gMap, rl.Vector2{X: 35, Y: 15}, 10, 15)
 
+       // Carve out rooms
        for _, tileIndex := range r1.GetInnerIndices() {
                gMap.Tiles[tileIndex] = Floor
        }
@@ -74,5 +79,10 @@ func GenerateDungeon(g *Game, mapWidth int, mapHeight int) GameMap {
                gMap.Tiles[tileIndex] = Floor
        }
 
+       // Carve out tunnel between rooms
+       for _, tileIndex := range GenerateTunnelIndices(g, r1.GetCenter(), r2.GetCenter()) {
+               gMap.Tiles[tileIndex] = Floor
+       }
+
        return gMap
 }
```

## A Minor Movement Bug-Fix
Taking a step back for a moment, you've likely been playing around with the movement a bit now that we have something to move around _in_. You may also have noticed that if you were to hold two keys down moving in the same direction (for example the 'north' and 'northeast' keys), your character moves faster.

If we look at the update code in `player.go`, we can figure out why:
```
func (p *Player) update() {
	// Process movements from movement action
	for movement := range p.movementActionSet {
		movementDelta := MOVEMENT_DELTAS[movement]

		// Find the target coordinates
		targetCoords := p.drawableEntity.mapCoords
		targetCoords.X += float32(movementDelta.dx)
		targetCoords.Y += float32(movementDelta.dy)

		if p.isValidMovementTarget(targetCoords) {
			p.drawableEntity.mapCoords = targetCoords
		}

		// Clear the movement from the action set
		delete(p.movementActionSet, movement)
	}
}
```

Here, we process each movement in the movement action set individually, and update the player after we've processed each one. This means that, if we hold down two movement keys, we're actually going to process the two movements individually. If we hold down 'north' and 'northeast', the deltaY value will be -1 for _each movement_ ... and the total deltaY will be -2!!

To fix this, we want to accumulate all of the deltas together _before_ we make any changes to the player position, and clamp movement in either direction to one step per update. Once we have the final clamped sum, _then_ we can validate the target location. This change looks as follows:
```diff
@@ -25,22 +25,30 @@ func (p *Player) render() {
 }
 
 func (p *Player) update() {
-       // Process movements from movement action
-       for movement := range p.movementActionSet {
-               movementDelta := MOVEMENT_DELTAS[movement]
-
-               // Find the target coordinates
-               targetCoords := p.drawableEntity.mapCoords
-               targetCoords.X += float32(movementDelta.dx)
-               targetCoords.Y += float32(movementDelta.dy)
+       var movementDelta MovementDelta
 
-               if p.isValidMovementTarget(targetCoords) {
-                       p.drawableEntity.mapCoords = targetCoords
-               }
+       // Process movements from each movement action
+       for movement := range p.movementActionSet {
+               tempMovementDelta := MOVEMENT_DELTAS[movement]
+               movementDelta.dx += tempMovementDelta.dx
+               movementDelta.dy += tempMovementDelta.dy
 
                // Clear the movement from the action set
                delete(p.movementActionSet, movement)
        }
+
+       // Clamp the movement deltas to ensure we don't process to big a step
+       movementDelta.dx = int(rl.Clamp(float32(movementDelta.dx), -1, 1))
+       movementDelta.dy = int(rl.Clamp(float32(movementDelta.dy), -1, 1))
+
+       // Find the target coordinates
+       targetCoords := p.drawableEntity.mapCoords
+       targetCoords.X += float32(movementDelta.dx)
+       targetCoords.Y += float32(movementDelta.dy)
+
+       if p.isValidMovementTarget(targetCoords) {
+               p.drawableEntity.mapCoords = targetCoords
+       }
 }
 
 func (p *Player) isValidMovementTarget(targetCoords rl.Vector2) bool {
```
## Basic dungeon generation
Now, on to the final section of this part of the tutorial - using the pieces we've built to put together an actual dungeon!

First, we need to add support for detecting if two rooms intersect. In `procgen.go`, let's add the following:
```diff
@@ -40,6 +40,13 @@ func (r *RectangularRoom) GetInnerIndices() []int {
        return indices
 }
 
+func (r *RectangularRoom) Intersects(other RectangularRoom) bool {
+       return r.TopLeft.X <= other.BottomRight.X &&
+               r.BottomRight.X >= other.TopLeft.X &&
+               r.TopLeft.Y <= other.BottomRight.Y &&
+               r.BottomRight.Y >= other.TopLeft.Y
+}
+
 func GenerateTunnelIndices(g *Game, pointA rl.Vector2, pointB rl.Vector2) []int {
        coords := []rl.Vector2{}
        indices := []int{}
```

Next, we'll define the parameters of the map. For now, we'll store some simple variables in the game file - this will be cleaned up later on. In `game.go`:
```diff
@@ -8,6 +8,10 @@ const PLAYER_INPUT_COOLDOWN int = 6
 
 var cameraZoom float32 = 2
 
+var roomMaxSize int = 10
+var roomMinSize int = 6
+var maxRooms int = 30
+
 type Game struct {
        spritesheet                rl.Texture2D
        player                     Player
```

Now, let's update the dungeon generation function accordingly in `procgen.go`
```diff
@@ -63,25 +70,47 @@ func GenerateTunnelIndices(g *Game, pointA rl.Vector2, pointB rl.Vector2) []int
        return indices
 }
 
-func GenerateDungeon(g *Game, mapWidth int, mapHeight int) GameMap {
+func GenerateDungeon(g *Game, maxRooms int, roomMaxSize int, roomMinSize int, mapWidth int, mapHeight int) GameMap {
        gMap := NewGameMap(g, mapWidth, mapHeight)
        g.gameMap = gMap
 
-       r1 := GetNewRectangularRoom(&gMap, rl.Vector2{X: 20, Y: 15}, 10, 15)
-       r2 := GetNewRectangularRoom(&gMap, rl.Vector2{X: 35, Y: 15}, 10, 15)
-
-       // Carve out rooms
-       for _, tileIndex := range r1.GetInnerIndices() {
-               gMap.Tiles[tileIndex] = Floor
-       }
+       roomList := []RectangularRoom{}
+
+       for range maxRooms {
+               // Generate the properties of the random room
+               roomWidth := rand.IntN(roomMaxSize-roomMinSize) + roomMinSize
+               roomHeight := rand.IntN(roomMaxSize-roomMinSize) + roomMinSize
+               x := rand.IntN(gMap.Width - roomWidth - 1)
+               y := rand.IntN(gMap.Height - roomHeight - 1)
+               newRoom := GetNewRectangularRoom(&gMap, rl.Vector2{X: float32(x), Y: float32(y)}, roomWidth, roomHeight)
+
+               // Ensure the room doesn't intersect with an existing room
+               canAddRoom := true
+               if slices.ContainsFunc(roomList, newRoom.Intersects) {
+        		canAddRoom = false
+		}
+ 
-       for _, tileIndex := range r2.GetInnerIndices() {
-               gMap.Tiles[tileIndex] = Floor
-       }
+               // If the room is valid, put it in
+               if canAddRoom {
+                       for _, tileIndex := range newRoom.GetInnerIndices() {
+                               gMap.Tiles[tileIndex] = Floor
+                       }
+
+                       if len(roomList) == 0 {
+                               // Put the player in the first room
+                               g.player.drawableEntity.mapCoords = newRoom.GetCenter()
+                       } else {
+                               for _, tileIndex := range GenerateTunnelIndices(g, newRoom.GetCenter(), roomList[len(roomList)-1].GetCenter()) {
+                                       gMap.Tiles[tileIndex] = Floor
+                               }
+                       }
+
+                       roomList = append(roomList, newRoom)
+               }
 
-       // Carve out tunnel between rooms
-       for _, tileIndex := range GenerateTunnelIndices(g, r1.GetCenter(), r2.GetCenter()) {
-               gMap.Tiles[tileIndex] = Floor
        }
 
        return gMap
```

Breaking this down, we start with an empty list of rooms. While we are not at our limit of 'max rooms', we will generate a new room with random height, width, and origin point. For each generated room, we check to see if it intersects with any other room we've already mapped - if we find an intersection, we move on. Otherwise, we start the process of carving out the room. 

If this is the first time we're carving out a room, we make sure we place the player in the center of it - this guarantees that we don't have the player starting in a wall. Otherwise, we find the previous room we carved, and connect it to the current room. Once the room is carved (and connected), we add it to the list. Once we've iterated through the max room number, we return the map to the caller.

You'll notice that the return here is setting the map to the game object, but the game object is being passed in already. Since a lot of the functions here rely on the game object (and not the game map being passed in), we'll remove the assignment and rely on the generate dungeon function assigning the room as a side effect. We may choose to clean this up later once we're generating multiple levels, but for now we'll leave this as is.

## Wrapping up
Another section down! At this point, we have an actual map we can traverse, using pieces of map generation that could be extended to other algorithms in the future. Next time, we'll modify the rendering of the map by implementing a field of view algorithm, which will prevent the whole map from being rendered up front.