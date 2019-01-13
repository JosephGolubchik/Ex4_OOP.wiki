<h1 align="center">
  Packman Game Project - Player Algorithm

<p>
<p align="center">
  <img width="779" height="410" src="https://github.com/JosephGolubchik/Ex4_OOP/blob/master/Capture.PNG?raw=true">
</p>

The algorithm used is the "A*" algorithm, which is a faster version of Dijkstra's algorithm for finding the shortest path. 
<br> <br>
"A* is an informed search algorithm, or a best-first search, meaning that it is formulated in terms of weighted graphs: starting from a specific starting node of a graph, it aims to find a path to the given goal node having the smallest cost (least distance travelled, shortest time, etc.). It does this by maintaining a tree of paths originating at the start node and extending those paths one edge at a time until its termination criterion is satisfied." <br>
For further reading: https://en.wikipedia.org/wiki/A*_search_algorithm <br>

First we find the best starting point for the player: <br>
The best location to start in would be on top of a fruit already, to automatically give you one point, so we go over every fruit and check which one has the most fruits close to it, then choose that fruit as the starting point. <br>
Then we check which fruit is closest to the player, and find the shortest path between it and the player and send him on the path that was found. <br>
The algorithm receives as input a visibility graph representation of our map - a graph where nodes are connected only if the line between them doesn't intersect with another line, so as long as the player walks along these lines, he won't go through an obstacle. <br>
The algorithm then goes over all of the edges and finds the combination of edges that makes the shortest path from the player to the closest fruit. <br>

<p align="center">
  <img width="643" height="488" src="http://www.dwarfcorp.com/mklingen/MotionPlanning/visibilitygraph.png">
</p>

 <br>
Before this we tried a different approach, also using A* algorithm - we represented the map with a grid instead of a graph, and used the algorithm on that grid. This approach was much slower and less accurate. <br>

<p align="center">
  <img width="692" height="633" src="http://www.dwarfcorp.com/mklingen/MotionPlanning/astar1.png">
</p>

Images from: https://www.gamasutra.com/blogs/MattKlingensmith/20130907/199787/Overview_of_Motion_Planning.php?print=1
</p>