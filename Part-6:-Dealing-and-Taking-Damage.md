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
+       "github.com/solarlune/paths"
 )
 
 type RectangularRoom struct {
@@ -113,5 +114,21 @@ func GenerateDungeon(g *Game, maxRooms int, maxMonsters int, roomMaxSize int, ro
 
        }
 
+       // Initialize pathing grid
+       pathArray := [][]rune{}
+
+       for x := range mapWidth {
+               for y := range mapHeight {
+                       tileIndex := gMap.CoordToIndex(rl.Vector2{X: float32(x), Y: float32(y)})
+                       if gMap.Tiles[tileIndex].Walkable {
+                               pathArray[x][y] = '.'
+                       } else {
+                               pathArray[x][y] = '#'
+                       }
+               }
+       }
+       g.pathGrid = paths.NewGridFromRuneArrays(pathArray, BASE_SPRITE_WIDTH, BASE_SPRITE_HEIGHT)
+       g.pathGrid.SetWalkable('.', true)
+
        return gMap
 }
```

Now that we have the grid initialized with walkable/non-walkable spaces, we want to update the cost of spaces when an enemy enters (and lower the cost when an enemy leaves). We can do this in the update function of `entity.go`:
```diff
@@ -82,6 +82,12 @@ func (e *Entity) update() {
 
        // Find the target coordinates
        targetCoords := e.drawableEntity.mapCoords
+
+       // Lower the cost, as the entity might be moving from this spot
+       currentCell := e.game.pathGrid.Get(int(targetCoords.X), int(targetCoords.Y))
+       if currentCell.Cost >= 6 {
+               currentCell.Cost -= 5
+       }
        targetCoords.X += float32(movementDelta.dx)
        targetCoords.Y += float32(movementDelta.dy)
 
@@ -95,6 +101,13 @@ func (e *Entity) update() {
        case Melee:
                fmt.Println("I'm attacking the entity!")
        }
+
+       // Raise the cost of the cell the entity is currently on, assuming it's not the player
+       playerCoords := e.game.player.drawableEntity.mapCoords
+       entityCoords := e.drawableEntity.mapCoords
+       if !rl.Vector2Equals(playerCoords, entityCoords) {
+               e.game.pathGrid.Get(int(entityCoords.X), int(entityCoords.Y)).Cost += 5
+       }
 }
 
 func (e *Entity) getEntityActionForTarget(targetCoords rl.Vector2) EntityAction {
```

While this might not be the most optimal way to handle this, we're lowering the cost of a cell when an entity moves off of it, assuming that the final cost would be no lower than the baseline cost of '1'. Then, when an entity moves _onto_ a cell, we raise the cost of that cell. The reason we check the player coords is to ensure we aren't raising the cost of the cell the player is on; if that cell cost too much it potentially would cause issues with enemies circling around the cell instead of going for the cell when they should be attacking the player.

The last piece here is to use this pathing grid to plan the next step for entities. In order to make this a little easier, we'll want to know if an entity is a player or not. Let's quickly add a flag to entities to indicate if it is the player or not
## Implementing Damage Dealing

## Handling Entity Death

## Wrapping Up