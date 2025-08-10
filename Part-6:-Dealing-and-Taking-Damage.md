On to Part 6! In this section, we'll be leveraging the foundation we laid in part 5 to establish actual combat - allowing the player to deal damage to an enemy, and allowing enemies to deal damage to the player. At the end of this section, we'll have a (very rudimentary) combat system in place.

## Giving Stats to Entities
To start, we want to give our entities health so that we have something that can be subtracted from. We already have an abstraction for entities that will represent the player and enemies (Entity) that is also distinct from the concept of an object placed at a position (DrawableEntity). In the libtcod tutorial, the `Entity` concept maps to our `DrawableEntity` concept - so the `Fighter` concept in the libtcod tutorial will map to our `Entity` concept. We've already achieved the composition that the tutorial outlines, as we've embedded a drawable entity in our Entity.

So, let's start by giving our entities some basic stats - max hp, current hp, defense, and power - in `entity.go`:
```diff
@@ -20,6 +20,10 @@ type Entity struct {
        viewRadius        int
        drawableEntity    DrawableEntity
        movementActionSet map[MovementAction]bool
+       maxHP             int
+       currentHP         int
+       defense           int
+       power             int
 }
```

We'll also want to initialize these values when we init an entity. There might be a problem you're noticing now with our initialization logic - currently, we are creating new entities every time we call initEntity, and returning a pointer to that entity. This is manageable when there are only three entity types we're dealing with (player, troll, goblin), but as we create more entities this is going to become a bigger problem. Ideally, we want a template for what an entity looks like, and when we initialize the player we can return a pointer to a fresh copy made from the template.

To do this, we want to define template entities that will hold the common components (view radius, color, glyph, base stats). In `entity.go`:
```diff
@@ -15,6 +15,25 @@ const (
        Stand
 )
 
+type EntityTemplate struct {
+       viewRadius int
+       glyph      Glyph
+       color      color.RGBA
+       maxHP      int
+       defense    int
+       power      int
+}
+
+var (
+       Player = EntityTemplate{viewRadius: 6, glyph: PlayerGlyph, color: rl.White, maxHP: 30, defense: 2, power: 5}
+       Troll  = EntityTemplate{viewRadius: 4, glyph: TrollGlyph, color: rl.DarkGreen, maxHP: 16, defense: 1, power: 4}
+       Goblin = EntityTemplate{viewRadius: 6, glyph: GoblinGlyph, color: rl.Lime, maxHP: 10, defense: 0, power: 3}
+)
+
+func (e *EntityTemplate) Spawn(g *Game, m rl.Vector2) *Entity {
+       return initEntity(g, m, e.glyph, e.color, e.viewRadius, e.maxHP, e.defense, e.power)
+}
+
 type Entity struct {
        game              *Game
        viewRadius        int
@@ -26,12 +45,16 @@ type Entity struct {
        power             int
 }
 
-func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) *Entity {
+func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, vr int, mh int, d int, p int) *Entity {
        return &Entity{
                game:              g,
-               viewRadius:        6,
+               viewRadius:        vr,
                drawableEntity:    initDrawableEntity(g, m, gl, t),
                movementActionSet: map[MovementAction]bool{},
+               maxHP:             mh,
+               currentHP:         mh,
+               defense:           d,
+               power:             p,
        }
 }
```
This defines a 'template' concept for entities, that holds values common to all entities - things like the reference to the game, current entity position, and moves that the entity is making aren't stored because they are entity specific. But starting stats and characteristics like color and view radius are stored in these templates. We then introduce a spawn concept that will take these elements and a game and position reference for the entity being spawned, and calls initEntity. At the end of this, we'll have a copy of an entity coming from a template, but each entity will be distinct and can be treated as an independent entity. To leverage this new spawning concept, we need to update our existing initEntity calls to Spawn calls.

In `game.go`:
```diff
@@ -39,7 +39,7 @@ func initGame() Game {
                spritesheet:                rl.LoadTexture("assets/16x16-RogueYun-AgmEdit.png"),
                state:                      WaitingForInput,
        }
-       game.player = initEntity(&game, rl.Vector2{X: 25, Y: 20}, PlayerGlyph, rl.White)
+       game.player = Player.Spawn(&game, rl.Vector2{X: 25, Y: 20})
        // This function assigns the new dungeon to the game map
        GenerateDungeon(&game, maxRooms, maxMonstersPerRoom, roomMaxSize, roomMinSize, GridWidth, GridHeight)
        game.camera = rl.Camera2D{
```

and in `game_map.go`:
```diff
@@ -66,9 +66,9 @@ func (g *GameMap) PlaceEntities(r RectangularRoom, m int) {
 
                if !entityCollides {
                        if rand.Float32() < 0.8 {
-                               g.Entities = append(g.Entities, *initEntity(g.game, entityMapCoords, GoblinGlyph, rl.Lime))
+                               g.Entities = append(g.Entities, *Goblin.Spawn(g.game, entityMapCoords))
                        } else {
-                               g.Entities = append(g.Entities, *initEntity(g.game, entityMapCoords, TrollGlyph, rl.DarkGreen))
+                               g.Entities = append(g.Entities, *Troll.Spawn(g.game, entityMapCoords))
                        }
                }
        }
```

Now, we have the stats we need for all of our entities initialized from a common template - but stored in distinct entities that will allow us to manipulate them separately!

## Making Monsters Move
Next, we need to add the ability for our monsters to move. We already have the basic movement set concept for our entity, so the question now is how to fill that movement set with actions the monsters will take. To accomplish this, we're going to add another concept - a component that will fill up the movement action set for our update function. In the libtcod tutorial, this is an 'AI' component - however, we can generalize this further to also include planning the actions for a player based on inputs. So instead of calling this AI, we'll call this a Planner. Let's create a new file called `planner.go`. In it, we're going to define what's known in Go as an 'Interface' - essentially, a collection of functions that define a contract for a type of object. If any structure implements all of the functions of an interface, then anything _calling_ the interface can operate with the object. 

So, we'll want an interface with a single function, that will take in an entity and return an action for them to take - this will allow different entities to have their own plans for how to proceed, even differing between entities of the same type! We can then start implementing types of planners. The first will be the Player planner, which will execute the update logic we have today. The second will be a HostileEnemy planner; eventually, this planner will move the enemy closer to the player and attack if necessary, but initially it will return a Stand action:
```
package main

import (
	rl "github.com/gen2brain/raylib-go/raylib"
)

type Planner interface {
	planNextAction(e *Entity) EntityAction
}

type PlayerPlanner struct {
}

func (p PlayerPlanner) planNextAction(e *Entity) EntityAction {
	// Generate the movement action set
	movementActionSet := map[MovementAction]bool{}
	var movementDelta MovementDelta

	for k, v := range e.movementActionSet {
		movementActionSet[k] = v
		delete(e.movementActionSet, k)
	}

	// Process movements from each movement action
	for movement := range movementActionSet {
		tempMovementDelta := MOVEMENT_DELTAS[movement]
		movementDelta.dx += tempMovementDelta.dx
		movementDelta.dy += tempMovementDelta.dy
	}

	// Clamp the movement deltas to ensure we don't process to big a step
	movementDelta.dx = int(rl.Clamp(float32(movementDelta.dx), -1, 1))
	movementDelta.dy = int(rl.Clamp(float32(movementDelta.dy), -1, 1))

	// Find the target coordinates
	targetCoords := e.drawableEntity.mapCoords

	// Lower the cost, as the entity might be moving from this spot
	currentCell := e.game.pathGrid.Get(int(targetCoords.X), int(targetCoords.Y))
	if currentCell.Cost >= 6 {
		currentCell.Cost -= 5
	}
	targetCoords.X += float32(movementDelta.dx)
	targetCoords.Y += float32(movementDelta.dy)

	return e.getEntityActionForTarget(targetCoords)
}

type HostileEnemyPlanner struct {
}

func (h HostileEnemyPlanner) planNextAction(e *Entity) EntityAction {
	return Stand
}
```

We then want to incorporate these planners into our update function for every entity. In `entity.go`:
```diff
@@ -19,24 +19,26 @@ type EntityTemplate struct {
        viewRadius int
        glyph      Glyph
        color      color.RGBA
+       planner    Planner
        maxHP      int
        defense    int
        power      int
 }
 
 var (
-       Player = EntityTemplate{viewRadius: 6, glyph: PlayerGlyph, color: rl.White, maxHP: 30, defense: 2, power: 5}
-       Troll  = EntityTemplate{viewRadius: 4, glyph: TrollGlyph, color: rl.DarkGreen, maxHP: 16, defense: 1, power: 4}
-       Goblin = EntityTemplate{viewRadius: 6, glyph: GoblinGlyph, color: rl.Lime, maxHP: 10, defense: 0, power: 3}
+       Player = EntityTemplate{viewRadius: 6, glyph: PlayerGlyph, color: rl.White, planner: PlayerPlanner{}, maxHP: 30, defense: 2, power: 5}
+       Troll  = EntityTemplate{viewRadius: 4, glyph: TrollGlyph, color: rl.DarkGreen, planner: HostileEnemyPlanner{}, maxHP: 16, defense: 1, power: 4}
+       Goblin = EntityTemplate{viewRadius: 6, glyph: GoblinGlyph, color: rl.Lime, planner: HostileEnemyPlanner{}, maxHP: 10, defense: 0, power: 3}
 )
 
 func (e *EntityTemplate) Spawn(g *Game, m rl.Vector2) *Entity {
-       return initEntity(g, m, e.glyph, e.color, e.viewRadius, e.maxHP, e.defense, e.power)
+       return initEntity(g, m, e.glyph, e.color, e.planner, e.viewRadius, e.maxHP, e.defense, e.power)
 }
 
 type Entity struct {
        game              *Game
        viewRadius        int
+       planner           Planner
        drawableEntity    DrawableEntity
        movementActionSet map[MovementAction]bool
        maxHP             int
@@ -45,10 +47,11 @@ type Entity struct {
        power             int
 }
 
-func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, vr int, mh int, d int, p int) *Entity {
+func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, pl Planner, vr int, mh int, d int, p int) *Entity {
        return &Entity{
                game:              g,
                viewRadius:        vr,
+               planner:           pl,
                drawableEntity:    initDrawableEntity(g, m, gl, t),
                movementActionSet: map[MovementAction]bool{},
                maxHP:             mh,
@@ -66,32 +66,7 @@ func (e *Entity) render() {
 }
 
 func (e *Entity) update() {
-       movementActionSet := e.planner.planMovementActionSet(e)
-       var movementDelta MovementDelta
-
-       // Process movements from each movement action
-       for movement := range movementActionSet {
-               tempMovementDelta := MOVEMENT_DELTAS[movement]
-               movementDelta.dx += tempMovementDelta.dx
-               movementDelta.dy += tempMovementDelta.dy
-       }
-
-       // Clamp the movement deltas to ensure we don't process to big a step
-       movementDelta.dx = int(rl.Clamp(float32(movementDelta.dx), -1, 1))
-       movementDelta.dy = int(rl.Clamp(float32(movementDelta.dy), -1, 1))
-
-       // Find the target coordinates
-       targetCoords := e.drawableEntity.mapCoords
-       targetCoords.X += float32(movementDelta.dx)
-       targetCoords.Y += float32(movementDelta.dy)
-
-       entityAction := e.getEntityActionForTarget(targetCoords)
+       entityAction := e.planner.planNextAction(e)
 
        switch entityAction {
        case Stand:
```

This is going to introduce a slight issue, however - without the target coordinates present in the update function, when we process the Move action we'll have an issue. We'll also have a problem when we eventually leverage the melee attack, as there's some logic we'll want to hang off that. At this point, it probably doesn't make sense for the entity actions to just be an enum, so lets make these actions implementations of an interface that we can use. In `entity.go`, let's add the following:
```diff
@@ -7,13 +7,41 @@ import (
        rl "github.com/gen2brain/raylib-go/raylib"
 )
 
-type EntityAction int
+type EntityAction interface {
+       performAction(e *Entity)
+}
+
+type MoveAction struct {
+       targetCoords rl.Vector2
+}
+
+func NewMoveAction(target rl.Vector2) MoveAction {
+       return MoveAction{targetCoords: target}
+}
 
-const (
+func (m *MoveAction) performAction(e *Entity) {
+       e.drawableEntity.mapCoords = m.targetCoords
+}
+
+type StandAction struct{}
+
+func (s *StandAction) performAction(e *Entity) {
+       // Do nothing
+}
+
+type MeleeAction struct {
+       targetCoords rl.Vector2
+}
+
+func (m *MeleeAction) performAction(e *Entity) {
+       fmt.Printf("I'm attacking the entity at %f, %f\n", m.targetCoords.X, m.targetCoords.Y)
+}
+
+/*const (
        Move EntityAction = iota
        Melee
        Stand
-)
+)*/
 
 type EntityTemplate struct {
        viewRadius int
@@ -67,15 +95,7 @@ func (e *Entity) render() {
 
 func (e *Entity) update() {
        entityAction := e.planner.planNextAction(e)
-
-       switch entityAction {
-       case Stand:
-               // Do nothing
-       case Move:
-               e.drawableEntity.mapCoords = targetCoords
-       case Melee:
-               fmt.Println("I'm attacking the entity!")
-       }
+       entityAction.performAction(e)
@@ -88,20 +108,20 @@ func (e *Entity) update() {
 func (e *Entity) getEntityActionForTarget(targetCoords rl.Vector2) EntityAction {
        // Validate the target position is in bounds
        if !e.game.gameMap.InBounds(int(targetCoords.X), int(targetCoords.Y)) {
-               return Stand
+               return &StandAction{}
        }
 
        // Validate the target position doesn't have an entity in it
        for _, otherEntity := range e.game.gameMap.Entities {
                if rl.Vector2Equals(targetCoords, otherEntity.drawableEntity.mapCoords) {
-                       return Melee
+                       return &MeleeAction{targetCoords: targetCoords}
                }
        }
 
        // Validate the target position is walkable, assuming it's in bounds
        targetIndex := e.game.gameMap.CoordToIndex(targetCoords)
        if e.game.gameMap.Tiles[targetIndex].Walkable {
-               return Move
+               return &MoveAction{targetCoords: targetCoords}
        }
-       return Stand
+       return &StandAction{}
 }
```

Here, we've defined a new EntityAction interface - anything that implements the performAction function will be considered an EntityAction. For stand actions, there's nothing to do (for now), so it's a no-op. For moves and melee actions, the structs contain target coordinates - remember, in Go an interface is a collection of functions. Structs are not required to have the same data fields, so stand, move, and melee actions are all considered EntityActions, even if stand has a different set of data from move and melee. For move, we update the entity's target location, and for melee we currently print out where we're attacking.

We also will need to update `planner.go` to return the right struct:
```diff
@@ -45,5 +45,5 @@ type HostileEnemyPlanner struct {
 }
 
 func (h HostileEnemyPlanner) planNextAction(e *Entity) EntityAction {
-       return Stand
+       return &StandAction{}
 }
```


Also, don't forget that we aren't actually calling update on the enemies right now. So in `game.go`:
```diff
@@ -1,8 +1,6 @@
 package main
 
 import (
-       "fmt"
-
        rl "github.com/gen2brain/raylib-go/raylib"
        fov "github.com/norendren/go-fov/fov"
 )
@@ -77,8 +75,8 @@ func (g *Game) update() {
 
        // Update the enemies
        if g.state == Playing {
-               for i := range g.gameMap.Entities {
-                       fmt.Printf("Entity %d is contemplating its turn\n", i)
+               for _, e := range g.gameMap.Entities {
+                       e.update()
                }
        }
```

If you build and run the application now, everything should look pretty much the same. We're printing a different message than before, but we can still move around and the enemies are still standing in place. So next, we need to figure out how to actually make the enemies move towards the target. In libtcod, we could leverage a pathing function to find the right next step - Raylib doesn't provide this for us. However, there's another library in Go we can take advantage of - https://github.com/SolarLune/paths . This library will allow us to build a path from an input map, and use the path to plan our next step.

The way this library will work, we'll need to maintain a grid object that keeps track of all the walkable tiles on the grid, as well as the cost for individual cells on the grid. We can initialize the walkable state once - when the map is first created - but the cost of each cell is going to change based on what is in the cell, and what we want the planner to do. A HostileEnemy planner, for example, will increase costs if a cell is occupied by another monster (and not the player). But let's say we had a RogueAgent planner - they might be motivated to attack _anything_, in which case cells with other enemies wouldn't have a high cost.

Let's start by creating the grid reference in `game.go`:
```diff
@@ -3,6 +3,7 @@ package main
 import (
        rl "github.com/gen2brain/raylib-go/raylib"
        fov "github.com/norendren/go-fov/fov"
+       paths "github.com/solarlune/paths"
 )
 
 const PLAYER_INPUT_COOLDOWN int = 4
@@ -26,6 +27,7 @@ type Game struct {
        player                     *Entity
        playerInputCooldownCounter int
        gameMap                    *GameMap
+       pathGrid                   *paths.Grid
        camera                     rl.Camera2D
        FOVCalc                    *fov.View
        state                      GameState
```

Remember, you'll need to bring the paths library into your project - which will involve running `go get` or having your IDE handle the import.

With the package and instance in our game, let's start initializing the grid - we want to track every cell that's walkable, and can do that when generating the map. Potentially, if we kept track of the elements as runes from the start (and translated those runes to tiles later) we wouldn't need to build this separate map in the first place. However, that would involve a fair amount of refactoring to save the cost of a once-per-level procgen operation. So we'll create our full map, and then at the end create the path grid for pathfinding in `procgen.go`:
```diff
@@ -6,6 +6,7 @@ import (
        "slices"
 
        rl "github.com/gen2brain/raylib-go/raylib"
+       paths "github.com/solarlune/paths"
 )
 
 type RectangularRoom struct {
@@ -113,5 +114,24 @@ func GenerateDungeon(g *Game, maxRooms int, maxMonsters int, roomMaxSize int, ro
 
        }
 
+       // Initialize pathing grid
+       pathArray := make([][]rune, mapHeight)
+       for i := range pathArray {
+               pathArray[i] = make([]rune, mapWidth)
+       }
+
+       for x := range mapWidth {
+               for y := range mapHeight {
+                       tileIndex := gMap.CoordToIndex(rl.Vector2{X: float32(x), Y: float32(y)})
+                       if gMap.Tiles[tileIndex].Walkable {
+                               pathArray[y][x] = '.'
+                       } else {
+                               pathArray[y][x] = '#'
+                       }
+               }
+       }
+       g.pathGrid = paths.NewGridFromRuneArrays(pathArray, BASE_SPRITE_WIDTH, BASE_SPRITE_HEIGHT)
+       g.pathGrid.SetWalkable('.', true)
+
        return gMap
 }
```

This initializes a 2D slice called pathSlice, and populates the values of the slice with either'.' for walkable tiles, or '#' for walls. We then make a grid from this slice, and align the 'walkable' notion with the '.' characters. Now that we have the grid initialized with walkable/non-walkable spaces, we want to update the cost of spaces when an enemy enters (and lower the cost when an enemy leaves). In order to do this, we'll first want to differentiate the player entity from other entities - we don't (right now) want to change the cost of a square based on enemy location.

In `entity.go`, add the following:
```diff
@@ -73,6 +73,7 @@ type Entity struct {
        currentHP         int
        defense           int
        power             int
+       isPlayer          bool
 }
 
 func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, pl Planner, vr int, mh int, d int, p int) *Entity {
@@ -86,6 +87,7 @@ func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, pl Planner, vr in
                currentHP:         mh,
                defense:           d,
                power:             p,
+               isPlayer:          false,
        }
 }
```

Then, when we create the player entity, we can update this field. In `game.go`:
```diff
@@ -40,6 +40,7 @@ func initGame() Game {
                state:                      WaitingForInput,
        }
        game.player = Player.Spawn(&game, rl.Vector2{X: 25, Y: 20})
+       game.player.isPlayer = true
        // This function assigns the new dungeon to the game map
        GenerateDungeon(&game, maxRooms, maxMonstersPerRoom, roomMaxSize, roomMinSize, GridWidth, GridHeight)
        game.camera = rl.Camera2D{
```

Now, we can update the movement action to change path cost only when the entity is not a player. In `entity.go`:
```diff
@@ -20,6 +20,15 @@ func NewMoveAction(target rl.Vector2) MoveAction {
 }
 
 func (m *MoveAction) performAction(e *Entity) {
+       if !e.isPlayer {
+               entityCell := e.game.pathGrid.Get(int(e.drawableEntity.mapCoords.X), int(e.drawableEntity.mapCoords.Y))
+               if entityCell.Cost >= 6 {
+                       entityCell.Cost -= 5
+               }
+
+               targetCell := e.game.pathGrid.Get(int(m.targetCoords.X), int(m.targetCoords.Y))
+               targetCell.Cost += 5
+       }
        e.drawableEntity.mapCoords = m.targetCoords
 }
 
@@ -37,12 +46,6 @@ func (m *MeleeAction) performAction(e *Entity) {
        fmt.Printf("I'm attacking the entity at %f, %f\n", m.targetCoords.X, m.targetCoords.Y)
 }
 
-/*const (
-       Move EntityAction = iota
-       Melee
-       Stand
-)*/
-
 type EntityTemplate struct {
        viewRadius int
        glyph      Glyph
```

This lowers the cost (ensuring we don't go below a baseline of 1) when an enemy is moving off of a cell, and then increases the cost of an enemy when they move onto a cell. The last part here is to update the HostileEnemy planner to actually move the entities! In `planner.go`:
```diff
@@ -45,5 +45,15 @@ type HostileEnemyPlanner struct {
 }
 
 func (h HostileEnemyPlanner) planNextAction(e *Entity) EntityAction {
-       return &StandAction{}
+       playerCoords := e.game.player.drawableEntity.mapCoords
+       playerCell := e.game.pathGrid.Get(int(playerCoords.X), int(playerCoords.Y))
+       entityCoords := e.drawableEntity.mapCoords
+       entityCell := e.game.pathGrid.Get(int(entityCoords.X), int(entityCoords.Y))
+
+       path := e.game.pathGrid.GetPathFromCells(entityCell, playerCell, true, false)
+       nextStep := path.Next()
+
+       nextAction := e.getEntityActionForTarget(rl.Vector2{X: float32(nextStep.X), Y: float32(nextStep.Y)})
+
+       return nextAction
 }
```

If you build this now, you'll still see the entities standing. That's because the drawableEntity update isn't being persisted, since the entity reference isn't a pointer (it's a value). This is an easy fix - in `drawable_entity.go`:
```diff
@@ -16,8 +16,8 @@ type DrawableEntity struct {
        tint      color.RGBA
 }
 
-func initDrawableEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) DrawableEntity {
-       return DrawableEntity{
+func initDrawableEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) *DrawableEntity {
+       return &DrawableEntity{
                game:      g,
                mapCoords: m,
                glyph:     gl,
```

and in `entity.go`:
```diff
@@ -70,7 +70,7 @@ type Entity struct {
        game              *Game
        viewRadius        int
        planner           Planner
-       drawableEntity    DrawableEntity
+       drawableEntity    *DrawableEntity
        movementActionSet map[MovementAction]bool
        maxHP             int
        currentHP         int
```

Now if you build and run, you'll see the monsters moving! However, you're likely to encounter an interesting bug. If you as the player move into a square that the monster is also likely to move in to, you'll both end up on the same square. Taking a step back, this happens because our sequence of events is:
1. Player updates, looking at the target square - right now, this square is empty
2. Monster updates, looking for the closest move to get to the player - this is the square the player is _currently_ in

Our movement action just updates the coordinates, so by the time we're processing an action we're moving regardless. The way we determine if we want to move is for `getEntityActionForTarget`. Here, we're looping through the other entities in the game map via the Entities list. However, this list doesn't include the Player, as we're treating it as a special entity with different controls. So, we need only to account for the player position as well when cacluating the next move. In `entity.go`:
```diff
@@ -116,6 +116,11 @@ func (e *Entity) getEntityActionForTarget(targetCoords rl.Vector2) EntityAction
                }
        }
 
+       // Validate the target position isn't the player (relevant for non-player entities)
+       if rl.Vector2Equals(targetCoords, e.game.player.drawableEntity.mapCoords) {
+               return &MeleeAction{targetCoords: targetCoords}
+       }
+
        // Validate the target position is walkable, assuming it's in bounds
        targetIndex := e.game.gameMap.CoordToIndex(targetCoords)
        if e.game.gameMap.Tiles[targetIndex].Walkable {
```

Now if you run the game, you should see that enemies will not move into the square the player currently occupies, and instead will try to attack the player.

In testing this, two bugs jumped out:
1. In a hallway, when the player moves diagonally, the enemy freezes
2. We're constantly seeing attack notifications

Let's start by fixing a bug we've introduced in determining the actions being planned. If the entity we're getting the action for is the player, we're now targeting ourselves with a melee action. The player's coordinates should only matter if the entity we're planning for is _not_ the player. In `entity.go`:
```diff
@@ -117,7 +117,7 @@ func (e *Entity) getEntityActionForTarget(targetCoords rl.Vector2) EntityAction
        }
 
        // Validate the target position isn't the player (relevant for non-player entities)
-       if rl.Vector2Equals(targetCoords, e.game.player.drawableEntity.mapCoords) {
+       if !e.isPlayer && rl.Vector2Equals(targetCoords, e.game.player.drawableEntity.mapCoords) {
                return &MeleeAction{targetCoords: targetCoords}
        }
```

This should get the message log to quiet down. Now, for the 'frozen enemies' bug. In order to make it easier to observe and confirm that enemies are truly 'stuck', it would help to be able to stand in one spot and pass turns so that enemies can move. Let's add a 'wait turn' button ('.' or keypad 5) by updating `action_enums.go`:
```diff
@@ -18,40 +18,44 @@ const (
        MOVE_SE
        MOVE_E
        MOVE_NE
+       MOVE_STAND
 )
 
 // Maps the input keys to the movement actions they should correspond to
 var MOVEMENT_KEYS map[int32]MovementAction = map[int32]MovementAction{
-       rl.KeyLeft:  MOVE_W,
-       rl.KeyKp4:   MOVE_W,
-       rl.KeyH:     MOVE_W,
-       rl.KeyRight: MOVE_E,
-       rl.KeyKp6:   MOVE_E,
-       rl.KeyL:     MOVE_E,
-       rl.KeyUp:    MOVE_N,
-       rl.KeyKp8:   MOVE_N,
-       rl.KeyK:     MOVE_N,
-       rl.KeyDown:  MOVE_S,
-       rl.KeyKp2:   MOVE_S,
-       rl.KeyJ:     MOVE_S,
-       rl.KeyY:     MOVE_NW,
-       rl.KeyKp7:   MOVE_NW,
-       rl.KeyU:     MOVE_NE,
-       rl.KeyKp9:   MOVE_NE,
-       rl.KeyB:     MOVE_SW,
-       rl.KeyKp1:   MOVE_SW,
-       rl.KeyN:     MOVE_SE,
-       rl.KeyKp3:   MOVE_SE,
+       rl.KeyLeft:   MOVE_W,
+       rl.KeyKp4:    MOVE_W,
+       rl.KeyH:      MOVE_W,
+       rl.KeyRight:  MOVE_E,
+       rl.KeyKp6:    MOVE_E,
+       rl.KeyL:      MOVE_E,
+       rl.KeyUp:     MOVE_N,
+       rl.KeyKp8:    MOVE_N,
+       rl.KeyK:      MOVE_N,
+       rl.KeyDown:   MOVE_S,
+       rl.KeyKp2:    MOVE_S,
+       rl.KeyJ:      MOVE_S,
+       rl.KeyY:      MOVE_NW,
+       rl.KeyKp7:    MOVE_NW,
+       rl.KeyU:      MOVE_NE,
+       rl.KeyKp9:    MOVE_NE,
+       rl.KeyB:      MOVE_SW,
+       rl.KeyKp1:    MOVE_SW,
+       rl.KeyN:      MOVE_SE,
+       rl.KeyKp3:    MOVE_SE,
+       rl.KeyKp5:    MOVE_STAND,
+       rl.KeyPeriod: MOVE_STAND,
 }
 
 // Maps the movement actions to the movement delta on the game grid
 var MOVEMENT_DELTAS map[MovementAction]MovementDelta = map[MovementAction]MovementDelta{
-       MOVE_N:  {dx: 0, dy: -1},
-       MOVE_NW: {dx: -1, dy: -1},
-       MOVE_W:  {dx: -1, dy: 0},
-       MOVE_SW: {dx: -1, dy: 1},
-       MOVE_S:  {dx: 0, dy: 1},
-       MOVE_SE: {dx: 1, dy: 1},
-       MOVE_E:  {dx: 1, dy: 0},
-       MOVE_NE: {dx: 1, dy: -1},
+       MOVE_N:     {dx: 0, dy: -1},
+       MOVE_NW:    {dx: -1, dy: -1},
+       MOVE_W:     {dx: -1, dy: 0},
+       MOVE_SW:    {dx: -1, dy: 1},
+       MOVE_S:     {dx: 0, dy: 1},
+       MOVE_SE:    {dx: 1, dy: 1},
+       MOVE_E:     {dx: 1, dy: 0},
+       MOVE_NE:    {dx: 1, dy: -1},
+       MOVE_STAND: {dx: 0, dy: 0},
 }
```

With this supported, we can see that the enemy truly doesn't move until the player is directly in line. If you were to print out the cells the enemies are attempting to move to, you'd notice that they keep trying to move to '#' cells, but that those cells are considered walkable. This is because by default cells are considered walkable, so we need to update the wall cells to _not_ be walkable. In `procgen.go`:
```diff
@@ -131,7 +131,7 @@ func GenerateDungeon(g *Game, maxRooms int, maxMonsters int, roomMaxSize int, ro
                }
        }
        g.pathGrid = paths.NewGridFromRuneArrays(pathSlice, BASE_SPRITE_WIDTH, BASE_SPRITE_HEIGHT)
-       g.pathGrid.SetWalkable('.', true)
+       g.pathGrid.SetWalkable('#', false)
 
        return gMap
 }
```

Also, we currently do not allow enemies to move diagonally through walls - in `planner.go`:
```diff
@@ -50,7 +50,7 @@ func (h HostileEnemyPlanner) planNextAction(e *Entity) EntityAction {
        entityCoords := e.drawableEntity.mapCoords
        entityCell := e.game.pathGrid.Get(int(entityCoords.X), int(entityCoords.Y))
 
-       path := e.game.pathGrid.GetPathFromCells(entityCell, playerCell, true, false)
+       path := e.game.pathGrid.GetPathFromCells(entityCell, playerCell, true, true)
        nextStep := path.Next()
 
        nextAction := e.getEntityActionForTarget(rl.Vector2{X: float32(nextStep.X), Y: float32(nextStep.Y)})
```
Now if you run the game, the enemies no longer freeze in hallways. However, you'll also likely notice that a bunch of enemies converge on you quickly - that's because we currently _always_ have the enemies updating, and they're _always_ moving towards the player. Since all enemies have a view radius, we only want them updating their hostile enemy planner if the player is visible. However, our FOV calc is per game right now, and centered on the player. Each entity should have their own FOV calc, and make decisions based on their current viewpoints. Let's start by adding the FOV to the entities and replacing the game-level FOV with the player-level FOV. In `entity.go`, we add the FOV calc initialization and updates:


```diff
@@ -5,6 +5,7 @@ import (
        "image/color"
 
        rl "github.com/gen2brain/raylib-go/raylib"
+       fov "github.com/norendren/go-fov/fov"
 )
 
 type EntityAction interface {
@@ -77,6 +78,7 @@ type Entity struct {
        defense           int
        power             int
        isPlayer          bool
+       FOVCalc           *fov.View
 }
 
 func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, pl Planner, vr int, mh int, d int, p int) *Entity {
@@ -91,6 +93,7 @@ func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, pl Planner, vr in
                defense:           d,
                power:             p,
                isPlayer:          false,
+               FOVCalc:           fov.New(),
        }
 }
 
@@ -101,6 +104,9 @@ func (e *Entity) render() {
 func (e *Entity) update() {
        entityAction := e.planner.planNextAction(e)
        entityAction.performAction(e)
+
+       // Update the FOV
+       e.FOVCalc.Compute(e.game.gameMap, int(e.drawableEntity.mapCoords.X), int(e.drawableEntity.mapCoords.Y), e.viewRadius)
 }
 
 func (e *Entity) getEntityActionForTarget(targetCoords rl.Vector2) EntityAction {
```

Now, in `game.go`, let's update everything to use the player FOV instead of the 'game' FOV:
```diff
@@ -2,7 +2,6 @@ package main
 
 import (
        rl "github.com/gen2brain/raylib-go/raylib"
-       fov "github.com/norendren/go-fov/fov"
        paths "github.com/solarlune/paths"
 )
 
@@ -29,7 +28,6 @@ type Game struct {
        gameMap                    *GameMap
        pathGrid                   *paths.Grid
        camera                     rl.Camera2D
-       FOVCalc                    *fov.View
        state                      GameState
 }
 
@@ -49,7 +47,6 @@ func initGame() Game {
                Rotation: 0,
                Zoom:     cameraZoom,
        }
-       game.FOVCalc = fov.New()
        return game
 }
 
@@ -63,7 +60,7 @@ func (g *Game) render() {
        rl.BeginMode2D(g.camera)
        g.gameMap.render()
        for _, e := range g.gameMap.Entities {
-               if g.FOVCalc.IsVisible(int(e.drawableEntity.mapCoords.X), int(e.drawableEntity.mapCoords.Y)) {
+               if g.player.FOVCalc.IsVisible(int(e.drawableEntity.mapCoords.X), int(e.drawableEntity.mapCoords.Y)) {
                        e.render()
                }
        }
@@ -79,13 +76,11 @@ func (g *Game) update() {
        // Update the enemies
        if g.state == Playing {
                for _, e := range g.gameMap.Entities {
+
                        e.update()
                }
        }
 
-       // Update the FOV
-       g.FOVCalc.Compute(g.gameMap, int(g.player.drawableEntity.mapCoords.X), int(g.player.drawableEntity.mapCoords.Y), g.player.viewRadius)
-
        // Update the camera
        g.camera.Target = g.getCameraTarget()
```

and in `game_map.go`:
```diff
@@ -83,7 +83,7 @@ func (g *GameMap) render() {
                mapCoords := g.IndexToCoord(index)
 
                if math.Abs(float64(playerCoords.X-mapCoords.X)) <= viewportWidthBuffer && math.Abs(float64(playerCoords.Y-mapCoords.Y)) <= viewportHeightBuffer {
-                       if g.game.FOVCalc.IsVisible(int(mapCoords.X), int(mapCoords.Y)) {
+                       if g.game.player.FOVCalc.IsVisible(int(mapCoords.X), int(mapCoords.Y)) {
                                RenderTileBasedGraphic(g.game, tile.LightGraphic.TileGlyph, mapCoords, tile.LightGraphic.FGColor)
                                g.ExploredTiles[index] = true
                        } else if g.ExploredTiles[index] {
```

Build and run this, and we should see similar behavior to before. You can confirm this by holding down the stand button - you should see more and more monsters find you over time.

Now, we can update the planning loop for monsters to only move when the player is visible - we may want monsters that can 'sense' the player in the future or update in other ways when the player is not visible, so we'll put this update in `planner.go`:
```diff
@@ -47,6 +47,10 @@ type HostileEnemyPlanner struct {
 func (h HostileEnemyPlanner) planNextAction(e *Entity) EntityAction {
        playerCoords := e.game.player.drawableEntity.mapCoords
        playerCell := e.game.pathGrid.Get(int(playerCoords.X), int(playerCoords.Y))
+
+       if !e.FOVCalc.IsVisible(int(playerCoords.X), int(playerCoords.Y)) {
+               return &StandAction{}
+       }
        entityCoords := e.drawableEntity.mapCoords
        entityCell := e.game.pathGrid.Get(int(entityCoords.X), int(entityCoords.Y))
```

Now, if you stand still, only enemies that can see you will come towards you. Extra cool, since Trolls have a shorter view distance, you should be able to encounter a troll in your visibility without it noticing you! You can imagine incorporating stealth mechanics of some kind to 'sneak' around near-sighted enemies, or possibly fold in a sound or scent component to determine 'visibility' with other senses, all using a similar workflow to sight! But we'll leave that for now, as we finally have enemies that move, use sight, and can plan a path to the player.

## Implementing Damage Dealing
I know the previous section was a lot to handle, but it laid a pretty meaty foundation and we're almost done with this chapter! In order to deal damage to entities, we'll want to know who is being targeted when a melee action occurs. In `entity.go`, let's make the following change:
```diff
@@ -3,6 +3,7 @@ package main
 import (
        "fmt"
        "image/color"
+       "math"
 
        rl "github.com/gen2brain/raylib-go/raylib"
        fov "github.com/norendren/go-fov/fov"
@@ -40,11 +41,13 @@ func (s *StandAction) performAction(e *Entity) {
 }
 
 type MeleeAction struct {
-       targetCoords rl.Vector2
+       targetEntity *Entity
 }
 
 func (m *MeleeAction) performAction(e *Entity) {
-       fmt.Printf("I'm attacking the entity at %f, %f\n", m.targetCoords.X, m.targetCoords.Y)
+       damage := int(math.Max(0, float64(e.power-m.targetEntity.defense)))
+       m.targetEntity.currentHP -= damage
+       fmt.Printf("Entity attacked for %d damage\n", damage)
 }
 
 type EntityTemplate struct {
@@ -118,13 +121,13 @@ func (e *Entity) getEntityActionForTarget(targetCoords rl.Vector2) EntityAction
        // Validate the target position doesn't have an entity in it
        for _, otherEntity := range e.game.gameMap.Entities {
                if rl.Vector2Equals(targetCoords, otherEntity.drawableEntity.mapCoords) {
-                       return &MeleeAction{targetCoords: targetCoords}
+                       return &MeleeAction{targetEntity: &otherEntity}
                }
        }
 
        // Validate the target position isn't the player (relevant for non-player entities)
        if !e.isPlayer && rl.Vector2Equals(targetCoords, e.game.player.drawableEntity.mapCoords) {
-               return &MeleeAction{targetCoords: targetCoords}
+               return &MeleeAction{targetEntity: e.game.player}
        }
 
        // Validate the target position is walkable, assuming it's in bounds
```

With this change, we're targeting an entity and not coordinates on a melee action. This makes it much easier for us to quickly manipulate the target's health - using the libtcod tutorial as a guide, we're making our damage amount a simple calculation: the power of the attacker minus the defense target. If that number is less than 0, we'll cap the value at 0 (so that attacks can't heal targets).

That's it! Thanks to the work we did earlier, getting an entity to cause damage is as simple as manipulating the target of the action.

## Handling Entity Death
Now that we're dealing damage (and taking it), we need to deal with death conditions. When the target's health hits 0, we want to remove the entity from the game - if the player's health hits 0, we'll want the game to end completely (for now). Again, thanks to the work earlier, it's a simple change we'll need to make. First, in `entity.go`, we need to update the values of our stats to be pointers - allowing us to modify the values as we go:
```diff
@@ -45,8 +45,8 @@ type MeleeAction struct {
 }
 
 func (m *MeleeAction) performAction(e *Entity) {
-       damage := int(math.Max(0, float64(e.power-m.targetEntity.defense)))
-       m.targetEntity.currentHP -= damage
+       damage := int(math.Max(0, float64(*e.power-*m.targetEntity.defense)))
+       *m.targetEntity.currentHP -= damage
        fmt.Printf("Entity attacked for %d damage\n", damage)
 }
 
@@ -76,10 +76,10 @@ type Entity struct {
        planner           Planner
        drawableEntity    *DrawableEntity
        movementActionSet map[MovementAction]bool
-       maxHP             int
-       currentHP         int
-       defense           int
-       power             int
+       maxHP             *int
+       currentHP         *int
+       defense           *int
+       power             *int
        isPlayer          bool
        FOVCalc           *fov.View
 }
@@ -91,10 +91,10 @@ func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, pl Planner, vr in
                planner:           pl,
                drawableEntity:    initDrawableEntity(g, m, gl, t),
                movementActionSet: map[MovementAction]bool{},
-               maxHP:             mh,
-               currentHP:         mh,
-               defense:           d,
-               power:             p,
+               maxHP:             &mh,
+               currentHP:         &mh,
+               defense:           &d,
+               power:             &p,
                isPlayer:          false,
                FOVCalc:           fov.New(),
        }
```

Then, we can easily remove entities from the game when they die by ensuring they don't end up in the entities list on the frame after they die. In `game.go`:
```diff
@@ -75,10 +75,14 @@ func (g *Game) update() {
 
        // Update the enemies
        if g.state == Playing {
+               newEntities := []Entity{}
                for _, e := range g.gameMap.Entities {
-
                        e.update()
+                       if *e.currentHP > 0 {
+                               newEntities = append(newEntities, e)
+                       }
                }
+               g.gameMap.Entities = newEntities
        }
 
        // Update the camera
```

If you run the game now, enemies will die (i.e. be deleted) when they get killed. Now, for the player. Still in `game.go`:
```diff
@@ -1,6 +1,8 @@
 package main
 
 import (
+       "fmt"
+
        rl "github.com/gen2brain/raylib-go/raylib"
        paths "github.com/solarlune/paths"
 )
@@ -19,6 +21,7 @@ type GameState int
 const (
        WaitingForInput GameState = iota
        Playing
+       WaitingToPlay
 )
 
 type Game struct {
@@ -70,11 +73,24 @@ func (g *Game) render() {
 }
 
 func (g *Game) update() {
-       // Update the player
-       g.player.update()
+       switch g.state {
+       case WaitingForInput:
+               // Check to see if we should still be playing
+               if *g.player.currentHP <= 0 {
+                       g.state = WaitingToPlay
+                       fmt.Println("You died")
+               } else {
+                       // Update the player
+                       g.player.update()
+
+                       // Update the camera
+                       g.camera.Target = g.getCameraTarget()
+
+                       // Update the cooldown timer
+                       g.playerInputCooldownCounter = max(0, g.playerInputCooldownCounter-1)
 
-       // Update the enemies
-       if g.state == Playing {
+               }
+       case Playing:
                newEntities := []Entity{}
                for _, e := range g.gameMap.Entities {
                        e.update()
@@ -82,17 +98,15 @@ func (g *Game) update() {
                                newEntities = append(newEntities, e)
                        }
                }
+               // Update the enemies
                g.gameMap.Entities = newEntities
-       }
 
-       // Update the camera
-       g.camera.Target = g.getCameraTarget()
-
-       // Update the cooldown timer
-       g.playerInputCooldownCounter = max(0, g.playerInputCooldownCounter-1)
+               // Set the state to WaitingForInput to give player control
+               g.state = WaitingForInput
+       case WaitingToPlay:
+               // Do nothing
+       }
 
-       // Set the state to WaitingForInput to give player control
-       g.state = WaitingForInput
 }
 
 func (g *Game) handleInput() {
```

Here, we've actually shifted the update cadence of the game to look at game states. If we're waiting for input, we only want to process player input (remember, when the player is updated, we shift the state to 'playing'). When we're playing, the game should be responding to the player's input. When the player dies (the check against the player's currentHP), we shift to a brand new state - WaitingToPlay. Right now, this state is more or less a 'black hole'. But this state can be useful for starting a new game (or restarting the game), or moving to a post-action screen in the future.

## Handlers and Corpses, Oh My!
For the last section of this chapter, we're going to do two (relatively) minor things. First, we want to replace dead entities with corpses - the sterotypical red '%' character.

Whenever an entity (including the player) dies, we want this action to occur. So let's a function to all entities that removes the entity, and replaces it with a corpse. First, we need an entity - the corpse. We'll make this corpse with its own glyph, so let's start there - in `glyphs.go`:
```diff
@@ -12,3 +12,6 @@ var WallGlyph Glyph = Glyph{GX: 3, GY: 2}   // #
 // Enemy glyphs
 var TrollGlyph Glyph = Glyph{GX: 4, GY: 5}  // T
 var GoblinGlyph Glyph = Glyph{GX: 7, GY: 6} // g
+
+// Item glyphs
+var CorpseGlyph Glyph = Glyph{GX: 5, GY: 2} // %
```

Next, we need a way to place the corpse. Right now, we have 'entity' concepts - but those are really moveable entities. We should have a concept for non-movable entities (items, if you will) that will still occupy space on the board but are walkable and can be interacted with. Let's create a new file `item.go` and add the following:
```
package main

import (
	"image/color"

	rl "github.com/gen2brain/raylib-go/raylib"
)

type ItemTemplate struct {
	glyph Glyph
	color color.RGBA
}

type Item struct {
	game           *Game
	drawableEntity *DrawableEntity
}

var (
	Corpse = ItemTemplate{glyph: CorpseGlyph, color: rl.Red}
)

func (i *ItemTemplate) Spawn(g *Game, m rl.Vector2) *Item {
	return initItem(g, m, i.glyph, i.color)
}

func initItem(g *Game, m rl.Vector2, gl Glyph, t color.RGBA) *Item {
	return &Item{
		game:           g,
		drawableEntity: initDrawableEntity(g, m, gl, t),
	}
}

func (i *Item) render() {
	i.drawableEntity.render()
}
```

This should look very similar to `entity.go`, and that's on purpose - we want to treat items as entities that can't move and don't update, but simply exist and render (until they're picked up - but we'll get to that later).

Now that we have a concept of items - with the corpse being our first item implemented - let's add them to the game. In `game_map.go`:
```diff
@@ -14,6 +14,7 @@ type GameMap struct {
        VisibleTiles  []bool
        ExploredTiles []bool
        Entities      []Entity
+       Items         []Item
        Width         int
        Height        int
 }
```

Finally, we need to add the hook for rendering items, in `game.go`:
```diff
@@ -62,6 +62,9 @@ func (g *Game) render() {
        rl.ClearBackground(rl.Black)
        rl.BeginMode2D(g.camera)
        g.gameMap.render()
+       for _, i := range g.gameMap.Items {
+               if g.player.FOVCalc.IsVisible(int(i.drawableEntity.mapCoords.X), int(i.drawableEntity.mapCoords.Y)) {
+			i.render()
+		}
+       }
        for _, e := range g.gameMap.Entities {
                if g.player.FOVCalc.IsVisible(int(e.drawableEntity.mapCoords.X), int(e.drawableEntity.mapCoords.Y)) {
                        e.render()
```
Now that the pieces are in place, let's revisit our death code. When an entity dies, all we need to do is spawn a corpse in its' place. In `game.go`:
```diff
@@ -81,6 +83,7 @@ func (g *Game) update() {
                // Check to see if we should still be playing
                if *g.player.currentHP <= 0 {
                        g.state = WaitingToPlay
+                       g.gameMap.Items = append(g.gameMap.Items, *Corpse.Spawn(g, g.player.drawableEntity.mapCoords))
                        fmt.Println("You died")
                } else {
                        // Update the player
@@ -99,6 +102,8 @@ func (g *Game) update() {
                        e.update()
                        if *e.currentHP > 0 {
                                newEntities = append(newEntities, e)
+                       } else {
+                               g.gameMap.Items = append(g.gameMap.Items, *Corpse.Spawn(g, e.drawableEntity.mapCoords))
                        }
                }
                // Update the enemies
```

Now, when an entity dies, the entity is replaced with a corpse that will be rendered as long as it's visible!

For the final piece of this section, we're going to refactor the input handling a bit. This will be more useful later, but right now when you die, none of the inputs that are being processed are used (and don't make sense in the context of the game). We'll address this by using different input handlers focused on different context.

Let's add a new file, `handler.go`, and add the following:
```
package main

import (
	rl "github.com/gen2brain/raylib-go/raylib"
)

type Handler interface {
	handleInput() bool
}

type GameHandler struct {
	game *Game
}

func (g *GameHandler) handleInput() bool {
	processedKey := false
	for key, action := range MOVEMENT_KEYS {
		if rl.IsKeyDown(key) {
			g.game.player.movementActionSet[action] = true
			processedKey = true
		}
	}

	return processedKey
}
```

You'll notice that the handler is similar to the old `handleInput` function - this handler doesn't have any game-specific logic (such as updating states or counters), it just takes input, logs the input in the player entity, and returns whether any key was pressed. With this handler, let's update `game.go`:
```diff
@@ -32,6 +32,7 @@ type Game struct {
        pathGrid                   *paths.Grid
        camera                     rl.Camera2D
        state                      GameState
+       handler                    Handler
 }
 
 func initGame() Game {
@@ -50,6 +51,7 @@ func initGame() Game {
                Rotation: 0,
                Zoom:     cameraZoom,
        }
+       game.handler = &GameHandler{game: &game}
        return game
 }
 
@@ -118,18 +120,16 @@ func (g *Game) update() {
 }
 
 func (g *Game) handleInput() {
-       if g.playerInputCooldownCounter <= 0 {
+       switch g.state {
+       case WaitingForInput:
                processedKey := false
-               for key, action := range MOVEMENT_KEYS {
-                       if rl.IsKeyDown(key) {
-                               g.player.movementActionSet[action] = true
-                               processedKey = true
-                               g.state = Playing
-                       }
+               if g.playerInputCooldownCounter <= 0 {
+                       processedKey = g.handler.handleInput()
                }
 
                // If we processed a key, reset the cooldown timer
                if processedKey {
+                       g.state = Playing
                        g.playerInputCooldownCounter = PLAYER_INPUT_COOLDOWN
                }
        }
```

Eventually, when we have other handlers, we'll map those to other states and add additional case statements.

## Wrapping Up
Phew - that was a long one. While the end result is that the entities we already had displayed were simply moving and attacking, the extra work done here hopefully will make the next few sections regarding items and powerups easier to digest, and easier to implement. For now, though, we have a game starting to take shape, with a goal (killing monsters) and an end condition (monsters killing you). Next time, we'll start surfacing some information to the player in an easier to digest format.