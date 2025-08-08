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

So, we'll want an interface with a single function, that will take in an entity and return a movement action set. We can then start implementing types of planners. The first will be the Player planner, which will return the entity's movement action set (since the player's movement action set is currently built via handling user input) while clearing the copy in the entity. The second will be a HostileEnemy planner; eventually, this planner will move the enemy closer to the player, but initially it will return a Stand action and print out a message:
```
package main

import (
	"fmt"
)

type Planner interface {
	planMovementActionSet(e *Entity) map[MovementAction]bool
}

type PlayerPlanner struct {
}

func (p PlayerPlanner) planMovementActionSet(e *Entity) map[MovementAction]bool {
	actionSet := map[MovementAction]bool{}

	for k, v := range e.movementActionSet {
		actionSet[k] = v
		delete(e.movementActionSet, k)
	}

	return actionSet
}

type HostileEnemyPlanner struct {
}

func (h HostileEnemyPlanner) planMovementActionSet(e *Entity) map[MovementAction]bool {
	actionSet := map[MovementAction]bool{}
	actionSet[MovementAction(Stand)] = true
	fmt.Println("Contemplating actions")
	return actionSet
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
@@ -63,16 +66,14 @@ func (e *Entity) render() {
 }
 
 func (e *Entity) update() {
+       movementActionSet := e.planner.planMovementActionSet(e)
        var movementDelta MovementDelta
 
        // Process movements from each movement action
-       for movement := range e.movementActionSet {
+       for movement := range movementActionSet {
                tempMovementDelta := MOVEMENT_DELTAS[movement]
                movementDelta.dx += tempMovementDelta.dx
                movementDelta.dy += tempMovementDelta.dy
-
-               // Clear the movement from the action set
-               delete(e.movementActionSet, movement)
        }
 
        // Clamp the movement deltas to ensure we don't process to big a step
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
## Implementing Damage Dealing

## Handling Entity Death

## Wrapping Up