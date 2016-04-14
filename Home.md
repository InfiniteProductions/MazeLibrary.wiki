Welcome to the _MazeLibrary_ wiki!

_MazeLibrary_ is divided in three parts:  
1. the maze generation code itself, which can create both "compact" version (ie: line-wize) of the maze or a block-wize version (one cell = one block, wall fill one entire cell),  
2. the maze display code using **MonoGame** Framework (can be use with **XNA** too if you need/want it),  
3. a grid helper library use to display board on screen.

Plus an additional tool: the **maze layout editor**, which allow you to create area with "solid wall", where no maze corridors can be carved. Or in fact any kind of thing, cell value meaning is up to you (it can be spawn point, exit point, bonus, trap, monster or anything else.)

The maze generator is display (and most generally speaking everything-) independent and can be use with any framework or display library on any platform, as it is pure C#.

The grid library can be use also to help you making board game (see included Tic Tac Toe example) or any kind of game which fit the entire screen, as scrolling/camera are not managed here.