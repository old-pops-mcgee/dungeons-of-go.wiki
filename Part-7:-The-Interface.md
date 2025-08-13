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

## Rendering the health bar

## Creating a message log

## Seeing entity names on hover

## Expanding the message log