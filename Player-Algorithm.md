<h1 align="center">
  Packman Game Project - Player Algorithm

<p>
<p align="center">
  <img width="870" height="340" src="https://github.com/JosephGolubchik/Ex4_OOP/blob/master/packmangame.png?raw=true">
</p>

The algorithm used is the "A*" algorithm, which is a faster version of Dijkstra's algorithm for finding the shortest path. <br>
First we find the best starting point for the player: <br>
The best location to start in would be on top of a fruit already, to automatically give you one point, so we go over every fruit and check which one has the most fruits close to it, then choose that fruit as the starting point. <br>
Then we check which fruit is closest to the player, and find the shortest path between it and the player and send him on the path that was found. <br>
The algorithm takes a fairly long time to calculate the paths, so we use a less precise version of it when we're far away from our destination, and a more precise version when we are close to it, or close to a box corner, to not go inside the wall accidentally. <br>
</p>