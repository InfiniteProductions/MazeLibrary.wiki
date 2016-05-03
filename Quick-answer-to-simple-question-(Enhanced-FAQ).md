This is a list of simple questions you may ask yourself especially if you don't like/want to read pages of documentation explaining everything but what you urgently need.
Don't hesitate to report an issue regarding this list if you believe your question has not already been answered here.

### How do I generate a maze, right now ?

### How can I get a maze build with block instead of these cryptic numbers ?

### How can I define a custom layout to put my maze inside ?

### Can I have a maze bigger than the actual screen/viewport size ?

Short answer: Yes.
Maze itself is not bound to any representation at all, it is perfectly possible to define a giant maze like 100x100 cells, then use any tiled map type rendering to display it on screen with a tile size like 64x64, so the maze itself would be 6400x6400, which obviously need some scrolling/camera.

### How can I handle collisions in order to prevent my sprite/player/whatever moving through walls ? Or simpler: how can I make walls solid ?

There is many ways to achieve this, you can for example use a logical view of the tiles, so using value '1' as solid wall, check before doing a move that player/foe destination tile is empty/open, otherwise, move is forbidden. This is obviously only valid for plain tile movement, even if it's smooth like in Pac-Man (player and ghosts doesn't move from one tile to another suddenly). For characters smaller than a tile, more work has to be done.
Physics library can be use also to automatically deal with collision, BEPU for a 3D maze, Farseer for a 2D one for example.