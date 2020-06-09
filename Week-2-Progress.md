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
It then checks if each of those three RGB values are all above 250, the value at which the pixel is white. If these conditions are met then the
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
Test