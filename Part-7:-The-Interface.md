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

var playerAttack color.RGBA = color.RGBA{0xE0, 0xE0, 0xE0, 1}
var enemyAttack color.RGBA = color.RGBA{0xFF, 0xC0, 0xC0, 1}
var playerDie color.RGBA = color.RGBA{0xFF, 0x30, 0x30, 1}
var enemyDie color.RGBA = color.RGBA{0xFF, 0xA0, 0xA0, 1}
var welcomeText color.RGBA = color.RGBA{0x20, 0xA0, 0xFF, 1}
var barText color.RGBA = rl.White
var barFilled color.RGBA = color.RGBA{0x0, 0x60, 0x0, 1}
var barEmpty color.RGBA = color.RGBA{0x40, 0x10, 0x10, 1}
```

## Rendering the health bar

## Creating a message log

## Seeing entity names on hover

## Expanding the message log