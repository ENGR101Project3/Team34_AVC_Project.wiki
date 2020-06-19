## Completion Documention
Specific Commit | [326fff3](https://github.com/ENGR101Project3/Team34_AVC_Project/commit/326fff35de64c5abad44f1207c4049a392897250)

# Challenge

## Approaches
We had a couple of ideas of how to approach the challenge section of this assignment. Both methods involve the theory that if you stick to one wall in a maze, it will guide you to the exit. After trying out both methods, we decided to go through with the latter one as we were more successful with that approach.

### Detect Red Sides
Our first approach was to detect if there was any red on the left and right columns and the top row. We were able to achieve this with the following code:

```
 bool redDetectedFront(ImagePPM image) {
 	for (int iCol = photoWidth*0.1; iCol < photoWidth*0.9; iCol++){ //80% of row (to avoid sides)
 		int curPixRed = get_pixel(image, photoHeight*0.75, iCol, 0);
 		int curPixGreen = get_pixel(image, photoHeight*0.75, iCol, 1);
 		int curPixBlue = get_pixel(image, photoHeight*0.75, iCol, 2);
 		if(curPixRed > 250 && curPixGreen < 20 && curPixBlue < 20) {
 			return true;
 		}
 	}
	return false;
 }

 //detect leftmost col
 bool redDetectedLeft(ImagePPM image) {
 	for (int iRow = photoHeight*0.6; iRow < photoHeight; iRow++) { //bottom 40% of coloumn (to avoid middle row)
 		int curPixRed = get_pixel(image, iRow, 0, 0);
 		int curPixGreen = get_pixel(image, iRow, 0, 1);
 		int curPixBlue = get_pixel(image, iRow, 0, 2);
 		if(curPixRed > 250 && curPixGreen < 20 && curPixBlue < 20) {
 			return true;
 		}
 	}
 	return false;
 }
```
(redDetectedRight(ImagePPM image) was the same as redDetectedLeft(ImagePPM image) except with column photoWidth-1)

We could then use this information to decide where the robot should go which we decided would follow these conditions:
- If there was no red left, then go left regardless of other sides
- If there was red left but no red forward, then go forward regardless of right side
- If there was red left and forward but no red right, the go right
- If all sides were red (i.e. a dead end), spin

We attempted this with the code:
```
if(!redDetectedFront(cameraView)){
	std::cout<<"Forward"<<std::endl;
	adjustSpeed(V_DEFAULT, V_DEFAULT); //vLeft = vRight
} else if(!redDetectedRight(cameraView)){
	while(redDetectedFront(cameraView)){
		std::cout<<"Right"<<std::endl;
		adjustSpeed(V_DEFAULT+(V_DEFAULT*0.05*align), V_DEFAULT); //vLeft > vRight
	}
} else if(align < 0){  //!redDetectedLeft(cameraView)){
	while(redDetectedFront(cameraView)){
		std::cout<<"Left"<<std::endl;
		adjustSpeed(V_DEFAULT, V_DEFAULT-(V_DEFAULT*0.05*align)); //vLeft < vRight
	}
} else{
	std::cout<<"NoWhiteLine Spinning";
	adjustSpeed(V_DEFAULT, -V_DEFAULT);
}
```

### Follow the Left Wall
![leftwall](https://cdn.discordapp.com/attachments/714790944871809056/723128282047971388/unknown.png)

Although this was the goal, due to the nature of the camera of the robot being offset by its position, the code needed to take into account all the misconceptions that the robot encountered.

Essentially its similar to detect the Red on the sides, except we are only checking the left side of the camera. Which is calculated by the `redDifference`. Based on this difference, we would turn the robot constantly to the right, of course there were problems with doing this as it sometimes overturned or did not turn enough when it detected the leftwall. So we used a loop at the time of its detection as a way to make it continuously turn. 
```
if (redDifference == (photoWidth/2)){int delay = 0;int delayy = 0;
		while (delay < photoWidth-127){
				adjustSpeed(vDefault, vDefault, true);
					delay++;
				}
		while (delayy < photoWidth-138){
				adjustSpeed(1.1, vDefault, true);
					delayy++;
				}
}
```
But then more problems occurred when it reached the U turn point. And all the robot could do was turn right, so we made another condition that would make the robot turn left when it encountered a wall when there was no left wall for it to follow. And this was once again made into a fixed while loop turn.

![uturn](https://cdn.discordapp.com/attachments/714790944871809056/723293671830716507/unknown.png)

It had to get quite specific in order to work as well as with a reasonable size of error. It worked, however the downside of this code is that it probably won't work with other types of mazes, as this has been carefully laid out specifically for this specific `challenge.txt` maze. Every turn had to be accounted for and consistent each run, otherwise the robot could make one wrong turn and break.

And it somehow worked. But completion was the price to pay. That is it breaks. But still works perfectly with core. 