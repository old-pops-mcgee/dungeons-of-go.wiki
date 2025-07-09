Welcome to Part 2 of the tutorial! You'll notice that the title of this page is different from the corresponding libtcod tutorial. This is because we kind of already have render functions and a generic entity (thanks to the DrawableEntity struct, which we embedded into our player). We also have the equivalent of our engine class present in `game.go`! So we're going to pick up roughly halfway through the libtcod Part 2, defining tile types to draw a map.

In the original tutorial, there's a lot of numpy work happening to define tiles in a performant way that allows us to iterate over the tiles. However, we don't need to be (AS) concerned with performance here - Go is a much speedier language than Python, and Raylib is also pretty performant. However, there are some good lessons to pull from the numpy approach, so let's outline our design a little big

* We'll have a map concept that (initially) will represent the entirety of our dungeon map
* This map will be a 1D slice of Tile objects, where each tile will be an instance of one of several basic tile types - initially, just walls and floors
* We'll use a utility function to translate a 2D coordinate (using our existing grid system) into a 1D index, as well as take the 1D index and project it back into a 2D coordinate system
* Since we'll have tile types present, we can add some basic functionality (such as "can this tile be entered") which will allow us to simulate solid objects like walls from moveable types like floors
* Every render call, we'll iterate over the items in the slice, rendering each item (with a foreground represented by the glyph, and a background defined by a basic rectangle) before rendering the player on top

As a bonus, we'll also incorporate a basic camera system - this will allow our maps (and eventually dungeons) to span much further than a single screen. So, let's get started!

## Setting up tile types and utilities

## Rendering tiles to the screen

## Processing movement against tile types

## Using a camera for bigger maps

## Wrapping Up