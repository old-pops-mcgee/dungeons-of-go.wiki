Welcome to Part 5 of the Dungeons of Go Tutorial! In this section, we'll be beginning to populate our dungeon level with enemies to attack - while we won't actual get to deal out any damage, we'll have a foundation for our combat that we can leverage in future sections.

## Removing player input cooldown
Before we dive in to adding entities, there is some cleanup we can do in order to improve our performance. You may have noticed, when running this locally or running the web build, that the game's performance is wildly different now that we aren't rendering every tile. Especially on web, where the cool down timer was basically non-existent. So we want to bump the cool down timer now, but we also don't want to have the game operating in such a way that when we have virtually _no_ tiles to render, the game moves ultra-fast.

The solution we'll pursue here is to remove the cooldown timer, and cap the FPS to a much lower number. Since the game is turn based and we don't want the player to move too fast, we'll set a low FPS to cap how many times per second we'll process a rendering change.

## Keeping Track of Enemies

## Rendering Enemies to the Screen

## Adding Melee Actions

## Wrapping Up