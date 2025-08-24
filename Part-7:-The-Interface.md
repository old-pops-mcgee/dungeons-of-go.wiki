Welcome to Part 7! In this section, we'll be taking a step back from the player and entity paradigm for a moment, and work on adding in a user interface to surface info about the player and entities on the board.

## A small bug fix
Before we dive in, as is becoming tradition, there's a small bug fix/refactor taking place. When playing with the end product of Part 6, I noticed a small jitter in enemy movement - this boiled down to us using the case statement to determine what actions to take with player and entity updates. If the player has moved, there's no reason why we wouldn't want to update the enemies in the same frame. With that in mind, the following changes should occur in `game.go`:
```diff
@@ -74,31 +74,27 @@ func (g *Game) render() {
                        e.render()
                }
        }
-       g.player.render()
+       if *g.player.currentHP > 0 {
+               g.player.render()
+       }
        rl.EndMode2D()
        rl.EndDrawing()
 }
 
 func (g *Game) update() {
-       switch g.state {
-       case WaitingForInput:
-               // Check to see if we should still be playing
-               if *g.player.currentHP <= 0 {
-                       g.state = WaitingToPlay
-                       g.gameMap.Items = append(g.gameMap.Items, *Corpse.Spawn(g, g.player.drawableEntity.mapCoords))
-                       fmt.Println("You died")
-               } else {
-                       // Update the player
-                       g.player.update()
-
-                       // Update the camera
-                       g.camera.Target = g.getCameraTarget()
+       if *g.player.currentHP <= 0 {
+               g.state = WaitingToPlay
+               g.gameMap.Items = append(g.gameMap.Items, *Corpse.Spawn(g, g.player.drawableEntity.mapCoords))
+               fmt.Println("You died")
+       } else {
+               // Update the player
+               g.player.update()
 
-                       // Update the cooldown timer
-                       g.playerInputCooldownCounter = max(0, g.playerInputCooldownCounter-1)
+               // Update the cooldown timer
+               g.playerInputCooldownCounter = max(0, g.playerInputCooldownCounter-1)
 
-               }
-       case Playing:
+       }
+       if g.state == Playing {
                newEntities := []Entity{}
                for _, e := range g.gameMap.Entities {
                        e.update()
@@ -113,10 +109,9 @@ func (g *Game) update() {
 
                // Set the state to WaitingForInput to give player control
                g.state = WaitingForInput
-       case WaitingToPlay:
-               // Do nothing
        }
-
+       // Update the camera
+       g.camera.Target = g.getCameraTarget()
 }
 
 func (g *Game) handleInput() {
(END)
```

## Defining Interface Colors
In order to start our interface, we'll first want to store some of the context-specific colors used in the rest of this part. Some of the colors (such as black and white, or entity colors) are fine as raylib definitions (i.e. `rl.White`). But especially as more enemies and items are added, we'll want to have colors outside the pre-defined palette. Create a new file `colors.go` and add the following:
```diff
package main

import (
	"image/color"

	rl "github.com/gen2brain/raylib-go/raylib"
)

var playerAttack color.RGBA = color.RGBA{0xE0, 0xE0, 0xE0, 255}
var enemyAttack color.RGBA = color.RGBA{0xFF, 0xC0, 0xC0, 255}
var playerDie color.RGBA = color.RGBA{0xFF, 0x30, 0x30, 255}
var enemyDie color.RGBA = color.RGBA{0xFF, 0xA0, 0xA0, 255}
var welcomeText color.RGBA = color.RGBA{0x20, 0xA0, 0xFF, 255}
var barText color.RGBA = rl.White
var barFilled color.RGBA = color.RGBA{0x0, 0x60, 0x0, 255}
var barEmpty color.RGBA = color.RGBA{0x40, 0x10, 0x10, 255}
```

## Rendering the health bar
Next, we'll want to render the health bar. In order to do this, we'll need to create a new file `render_functions.go`. This will hold our bar-drawing code (as well as other rendering functions in the future).
```
package main

import (
	"fmt"

	rl "github.com/gen2brain/raylib-go/raylib"
)

var fontSize int32 = 20

func renderBar(currentValue, maxValue, totalWidth int) {
	barWidth := int32((float32(currentValue) / float32(maxValue)) * float32(totalWidth) * float32(BASE_SPRITE_WIDTH))

	rl.DrawRectangle(0, int32(45*BASE_SPRITE_WIDTH), int32(totalWidth*BASE_SPRITE_WIDTH), int32(BASE_SPRITE_HEIGHT), barEmpty)
	if barWidth > 0 {
		rl.DrawRectangle(0, int32(45*BASE_SPRITE_WIDTH), barWidth, int32(BASE_SPRITE_HEIGHT), barFilled)
	}
	rl.DrawText(fmt.Sprintf("HP: %d / %d", currentValue, maxValue), 0, int32(45*BASE_SPRITE_HEIGHT), fontSize, barText)
}
```

In order to get the bar to appear, we'll need to add the render function call to our render loop. In `game.go`:
```diff
@@ -78,6 +78,8 @@ func (g *Game) render() {
                g.player.render()
        }
        rl.EndMode2D()
+       rl.DrawRectangle(0, int32(45*BASE_SPRITE_WIDTH), int32(rl.GetScreenWidth()), int32(rl.GetScreenHeight()-45*BASE_SPRITE_HEIGHT), rl.Black)
+       renderBar(*g.player.currentHP, *g.player.maxHP, int(fontSize))
        rl.EndDrawing()
 }
```

There's also a bug in setting up our player health that is exposed with this render function. To address the bug, make the following change in `entity.go`:
```diff
@@ -85,14 +85,16 @@ type Entity struct {
 }
 
 func initEntity(g *Game, m rl.Vector2, gl Glyph, t color.RGBA, pl Planner, vr int, mh int, d int, p int) *Entity {
+       maxHP := mh
+       currentHP := mh
        return &Entity{
                game:              g,
                viewRadius:        vr,
                planner:           pl,
                drawableEntity:    initDrawableEntity(g, m, gl, t),
                movementActionSet: map[MovementAction]bool{},
-               maxHP:             &mh,
-               currentHP:         &mh,
+               maxHP:             &maxHP,
+               currentHP:         &currentHP,
                defense:           &d,
                power:             &p,
                isPlayer:          false,
```
## Creating a message log

## Seeing entity names on hover

## Expanding the message log