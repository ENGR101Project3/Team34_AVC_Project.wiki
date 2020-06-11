_Core Code Completed_ 

On Saturday **7**/6
## Core Documentation 
Specific Commit | [5f5c315](https://github.com/ENGR101Project3/Team34_AVC_Project/commit/5f5c31568c3fb37e21e8e58e1794e498cd5f9adb)

The variables initialised:
```
double vLeft = 10.0;
double vRight = 10.0;

int photoWidth = 150;
int photoHeight = 100;
```
The code is designed to detect and process information based on the robots FOV. 

As shown in the image, the area that encompasses the teal rectangle outline is what the robot constantly sees i.e. its camera. The dimensions of this camera is stored in `photowidth` and `photoheight`. 

![fov](https://cdn.discordapp.com/attachments/354906420824768523/719781516992970812/fov1.PNG)

We can assume that each instance of what the robot sees is called a frame. And each frame that it sees is handled by the infinite while loop, which means every time the while loop is run, a new frame is taken.

Each frame is taken by using the robots built in function `takepicture()` which stores what it sees in a simple PPM file. That frame is then analysed by a for loop, which will go through each row and grab the RGB values of every pixel in the middle of that row. It then stores those values in local variables.
```
takePicture();
SavePPMFile("i0.ppm",cameraView);
		
int totalWhitePixels = 0;
int totalWhiteIndexes = 0;
		
for(int curCol = 0; curCol < photoWidth; curCol++) {
   int curPixRed = get_pixel(cameraView, photoHeight / 2, curCol, 0);
   int curPixGreen = get_pixel(cameraView, photoHeight / 2, curCol, 1);
   int curPixBlue = get_pixel(cameraView, photoHeight / 2, curCol, 2);

```
It then checks if each of those three RGB values are all above 250, the value at which the pixel is white. If these conditions are met then the pixel is stored in totalWhiteIndexes and a running totalWhitePixels is also added to measure one white pixel. This will keep running to check how many white pixels there are in each row.
```
   // for loop continued 
   if(curPixRed > 250 && curPixGreen > 250 && curPixBlue > 250) {
      std::cout << "curWhitePix: " << curCol << std::endl;
      totalWhiteIndexes += curCol;
      std::cout << "Total White Index: " << totalWhiteIndexes << std::endl;
      totalWhitePixels++;
      std::cout << "Total White: " << totalWhitePixels << std::endl;
   } 
}
```
Afterwards, when the for loop is finished, i.e. it has finished analysing the current frame. The totals are then calculated to produce the `distanceFromCentre` which we will use to check how off-centre the robot is based on its current frame.
```
int whitePositionAvg = (int) totalWhiteIndexes / totalWhitePixels;
int distanceFromCentre = (int) (photoWidth/2) - whitePositionAvg;
```
Based on the `distanceFromCentre` we adjust the turning rate of the robot as needed to keep it at the centre.
> Note: This is purely referenced on the pseudocode as well as our group discussion, To improve the documentation for our coding duo (Sam & Naomi) I may have to attend their coding sessions and take note to understand their method of approach.
So read this with a grain of salt - Ellan.

## Core Debugging
Wednesday **10**/6
Specific Commits | [91a55e7](https://github.com/ENGR101Project3/Team34_AVC_Project/commit/91a55e7882a57eac55a750738842106882c3f27c) & [6de1ea9](https://github.com/ENGR101Project3/Team34_AVC_Project/commit/6de1ea96c475228a3afb97c50abdeb79546942de)

Ellan and Emily met at 2pm on Thursday to debug and make the core code more efficient. We fixed a number of small issues regarding the core code. These included:

### 1. Fixing the Swaying Motion
As Sam and Naomi commented on previously, the robot was moving in a swaying motion (even on a straight line). This is because we were changing the left and right velocity by a fixed value, so in some cases it was overshooting, and in others it wasn’t turning enough. To fix this we made the change in velocity proportional to the distanceFromCentre by multiplying it by 0.5. This meant that it would only turn slightly for small bends and also turn more sharply for tighter corners, making it move in a much more smooth way.

Drunk & Swaying                 **VS**                    Law Abiding Citizen

![fov1](https://cdn.discordapp.com/attachments/354906420824768523/720486052103454740/drunk.gif)
![fov1](https://cdn.discordapp.com/attachments/354906420824768523/720487557766578216/straight.gif)

### 2. Fixing the Ending Error
We also solved a small error when the robot can no longer see the white line in the camera view. Previously it would crash and present an error method. We put in a conditional statement so that it would only run when the totalWhitePixels doesn’t equal 0, and if it did equal 0, then it would print the line “White Line Gone” and break the loop. This way the program no longer crashes and we can also use the if/else statement when we code the challenge bit since our program will now be able to differentiate when there’s a white line to follow or just red borders of maze.

### 3. Following the Path More Accurately
We also changed the horizontal line that we get the pixel values from so that the robot now checks the row closest to it (the bottom row) rather than the center row. We found that this adjustment made the robot follow the white line more accurately. However, we came across an issue whilst coding this as the row should be at x = photoHeight, however it didn’t seem to work unless we divided it by a number for some reason - so we worked around this by dividing it by 1.001. A little bit cheeky but it does the trick!

### 4. Improving Efficiency
We also made the program more efficient by making a function to change the left and right velocities.

### 5. Improving Efficiency Further
Efficiency has been improved by creating a new variable 'vDefault' which is the set speed of the robot. This means if we want to change the speed of the robot, we can do so by simply changing one value rather than multiple. The change in L and R wheel velocities are also now scaled in accordance to the default velocity (however still mostly accurate to default velocities around 10-30 range).  