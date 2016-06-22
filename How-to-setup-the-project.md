First , download or clone the source files.  
'git clone https://github.com/DavidBarishev/DDtankFarmingBot.git'

The project should work on all platforms , but it was tested on Windows.

## Requirements 
- Your screen should be bigger than the game area
- you will need to adjust the globals file according to your monitor. The method I used is to take a screenshot while the game was black and without the fancy colorful outline , and edit it in paint. You can also take a screenshot while the game is loaded , and you will have to guess where the game area is , just take your time   
```
X_GAME - should be the first top left game pixel , x coordinate 
Y_GAME - should be the first top left game pixel , y coordinate 


GAME_WIDTH = the distance from the top left pixel to the top right pixel
GAME_HEIGHT = the distance from the top left pixel to the bottom left pixel
```
- You should be playing without zoom in the browser.
