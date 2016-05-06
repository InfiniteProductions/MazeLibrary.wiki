## Preparation

First you need to compile MazeLibrary to your platform/processor/dotnet version (ex: dotnet 4.5 to use it with MonoGame 3.5) and add it to your project's references (see your editor/tool for how to do it).

## Maze Generation

In order to create a new maze, you just need to call the constructor as follow:

`using MazeLib;`

`Maze myMaze = new Maze(10, 10);`

it will generate the base object which will hold a 10x10 _cells_(1) basic maze.

The just call:

`myMaze.GenerateTWMaze_GrowingTree();`

To actually generate the maze itself using the Growing Tree algorithm.

The maze generated is a 2D array which contains a line-wise representation of the maze as follow:
```
M[0]= 12 6 4 12 6 12 10 14 10 6
M[1]= 5 9 3 5 9 3 4 5 8 3
M[2]= 5 12 10 3 8 10 7 5 12 6
M[3]= 13 3 12 10 10 10 7 9 3 5
M[4]= 5 12 7 12 2 12 11 10 6 5
M[5]= 5 5 5 5 12 3 12 6 1 5
M[6]= 5 1 5 5 9 6 5 9 10 3
M[7]= 9 6 5 9 6 5 9 10 6 4
M[8]= 4 5 9 6 13 3 8 6 1 5
M[9]= 9 11 10 3 9 10 10 11 10 3
```  

With each number is a bits array of walls surrounding each cell, walls are defined as:

North = 0x1, West = 0x2, South = 0x4, East = 0x8  

So we've got:  
cell value           meaning  
0                    no wall  
1                    wall on the top/north side  
2                    wall of the left/west side  
...  
3                    walls both on north and west sides  
  
15                   closed cell (may not be possible, depending on picking method)  


(1) the word "cell" here means an open passage with up to four line walls around it.

### Pick method  
The pick method define how the next carved cell is chosen among the candidate cells. See reference for more details about the standard pick method and how it affect the generated maze.
The available pick methods are:
* oldest
* newest
* random
* cyclic
* Kit

The first threes are explained deeply on Jamis Buck's maze page, so I won't repeat what he's great work on these.  

The _cyclic_ picking method took the first cell from the list, then the second, then the third and so on until the full list has been browse, then, it starts back at first, second, ... to the end. Creating infinite **cycles** from 0 to n, until the full list is empty. Note the method itself doesn't care about cell list content, we just use an **index** here, and this index "moves" from 0 to _n_, _n_ = number of items in the list **WHEN** the cell is picked.  

The _Kit_ picking method is similar in spirit to the previous method, except instead of starting again from 0, it start from _n_ down to zero, then start a new full cycle again. Does this ring a bell ? The name comes from Kinght Raider (truly) smart car named K.I.T.T. (a Pontiac Firebird Trans Am 1982, then a Ford Mustang Shelby GT500 KR), guess it has loose a T on it's way there.

## Linewise mazes  
details, how to deal with them

## Blockwise mazes  

Blockwise mazes are 

### Display maze
Requirement: MonoGame (or XNA)

## Reference

Jamis Buck's [blog about maze generation](http://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap), and this [page](http://weblog.jamisbuck.org/2015/10/31/mazes-blockwise-geometry.html) on how to build blockwise maze from linewise ones.