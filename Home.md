# Dungeons of Go
Welcome to the Dungeons of Go wiki. This wiki will be the home of the steps following the libtcod Roguelike tutorial: https://rogueliketutorials.com/tutorials/tcod/v2/ . Each page will aim to roughly replicate the corresponding pages in the libtcod tutorial. However, there are several key distinctions between the libtcod tutorial and this one:

* This tutorial is going to be **written in Go**, _not Python_
* This tutorial will use the **Raylib library (version 5.5)**, _not libtcod_
* This tutorial will be built to **work for desktop and web**, _not just desktop_


As such, some of the tutorial will focus on minor changes required for web builds, as well as implementing some of the convenience functions present in libtcod. There will also be architectural changes made when appropriate, given the libtcod tutorial relies on classes and Go doesn't support classes.