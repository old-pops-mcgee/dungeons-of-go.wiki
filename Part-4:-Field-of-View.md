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

Additionally, with the camera changes made in Part 2, the viewport size is too large at this point. The WindowWidth and WindowHeight variables were scaled down by a factor of 2 (i.e. removing the `2*` from the definitions in `web_env.go`) to accommodate the web portal size. A reminder - the latest state of the game can be played on the web at https://oldpopsmcgeegaming.itch.io/dungeons-of-go !
