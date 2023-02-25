Welcome to the JHF_Dijkstra-s-Algorithm wiki!

If your graphical representation of your network is in 0...inf format then
this code will be able to handle user inputs of 0...inf since MATLAB is
in 1...inf format. The outputs are even converted back to 0...inf format for easy analysis with your visualization. 
If your graphical representation is in 1...inf then no
actions/conversions are taken on the source and destination code.

(1,2) = distance from 0 to vertex #1 which equals 4
(2,8) = distance from 1 to vertex #7 which equals 11

This code also has extra features. One extra feature is checking
for out of range source and destination nodes that the user inputs.
The other feature is exit handling in case the user wants to exit the
program after the program has been started. These features are mostly
unnecessary for the Dijkstra’s Algorithm but have some utility.

The cost matrix can be changed and defined manually.

This is the default node map.
![Week 7 Assignment image(1)](https://user-images.githubusercontent.com/71987627/221325230-47445be6-1b3e-4233-90d9-cb6cf81ca6da.jpg)
