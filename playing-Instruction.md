<h1 align="center">
  Pacman Game Project - Playing Instructions
</h1>

<p>
  

<p align="center">
  <img width="870" height="340" src="https://github.com/JosephGolubchik/Ex4_OOP/blob/master/firstgui.png?raw=true">
</p>

To play the game run the file 'Launcher.java'.
  This will open a window with an empty map and a menu bar with two buttons:
  Open - This will let you select a game file, which is a CSV file that contains the information about the board.

<table align="center">
  <tr>
    <th>Type</th>
    <th>ID</th> 
    <th>Lat</th>
    <th>Lon</th>
    <th>Alt</th>
    <th>Speed/Weight</th>
    <th>Radius</th>
    <th>1</th>
    <th>2</th>
    <th>0</th>
  </tr>
  <tr>
    <th>P</th>
    <th>1</th> 
    <th>32.1038912261149</th>
    <th>35.20699924989547</th>
    <th>0.0</th>
    <th>10.0</th>
    <th>1.0</th>
  </tr>
  <tr>
    <th>F</th>
    <th>0</th> 
    <th>32.10447009936512</th>
    <th>35.20799300018584</th>
    <th>0.0</th>
    <th>1.0</th>
  </tr>
  <tr>
    <th>F</th>
    <th>1</th> 
    <th>32.104762143527395</th>
    <th>35.20826330026482</th>
    <th>0.0</th>
    <th>1.0</th>
  </tr>
</table>

The first column is the type of the entity: <br>
"P" - packman, "F" - fruit, "G" - ghost, "B" - box 
The second column is the objects ID. <br>
The third, fourth and fifth columns are the coordinates of the object. <br>
The sixth column is the speed of the packmans and ghost, or the weight of the fruit (how much point you get for eating it). <br>
The seventh column is the eating radius of the packmans (how close the packman needs to get to a fruit to eat it). <br>
The eight column tells you how many packmans there are, the ninth is how many fruits there are and the tenth is how many ghosts there are. <br>

Once a file has been opened, the display will update to show the initial condition of the game.

<p align="center">
  <img width="870" height="340" src="https://github.com/JosephGolubchik/Ex4_OOP/blob/master/packmangame.png?raw=true">
</p>

After a game file has been opened, you can press the run button to let the game start. <br>
The algorithm will start moving the packman in the best path, which is constantly recalculated.

</p>