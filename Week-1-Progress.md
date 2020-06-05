_The Team Log in more Detail_

From Tuesday **2**/6 to Friday **5**/6
## Assigning Roles
**Roles:**
* **Project Manager** - Emily
  * _(organising team meetings, reporting regularly on progress)_

* **Software Architects** - Naomi & Sam
  * _(writing core code and extending functionality)_

* **Software Writing** - Ellan
  * _(testing and documentation (debugging software and committing to_
_git, writing test cases and documenting performance against milestones)_

## Discussion
> The overall structure of our code building process consisted of the **Start and End Model**. This was to improve the efficiency within our group as well as provide us enough leeway in case things did not go as planned.

The **Start Group** is handled by the Software Architects, as they are the main programmers and will essentially code most of the entire program themselves. Implementing C++ principles into the creation of the program.

The **End Group** involves the Software Writer and Project Manager where we debug and finalise the code, as well as give feedback and suggestions to the Start Group on possible extra features or improvements. This also requires updating the GitHub Repository and making changes to the schedule if needed.

The beauty of this model is that debugging will not take as long as writing the code, which means the **Start Group** can immediately start on the next part of the program after the code is finalised. Essentially, while the **End Group** is updating the documents of our progress and adjusting as needed, the **Start Group** has already progressed into the next part of the program.

Initially we had two Software Writers but we have agreed to switch to two Software Architects instead, mainly because there is no need for two people to debug code, and so it would be a waste of manpower. Of course the roles are only suggesting our main tasks for the project, we have agreed to help each other in our roles if needed or if one of our members has another commitment to attend to that they cannot participate in a task.

### Finalising Plan
The plan is now being finalised, we will begin working on the algorithm for the core this Friday. We will be addressing compatibility issues as well as deciding whether or not to incorporate Mac users as part of our audience

## Plan Going Forward
During our meeting on Thursday, we discussed a plan for the logistics of working on the code together. This is to ensure everyone is on the same page and has an understanding of their own responsibilities throughout the following two weeks. The plan is as follows:

1.  Meet via discord to discuss the algorithm for the current section (core/comp/chall). he outcome of this meeting will be a set of comments within the relevant file(s) describing the algorithm in plain english. These comments will remain in the code to serve as the initial documentation in the code (more documentation added along the way). This is to ensure that every member has the same understanding of the direction of our code, so we can all contribute effectively with the same goals in mind. Communication is key!

2.  The **Start Group** which includes the software architects, Sam and Naomi, will then work together to code the program guided by the commented algorithm. We will aim for this to be complete by Wednesday each week to give Ellan and Emily enough time to carry out the next step.

3.  The **End Group** which includes the  software writer, Ellan, and project manager, Emily, will then work together to debug the code, add/remove anything to ensure the code is efficient, relay any issues back to the group, and finally merge the branch(es) into the main branch once satisfied with the code.

4.  Emily will be responsible for the team log that will be kept and updated throughout the week to keep track of progress and assist with the writing of the weekly report. Ellan will be responsible for the weekly report but we will meet as a group to discuss and finalise the report together.

### Algorithm for Core

Specific Commit | [a1fac03](https://github.com/ENGR101Project3/Team34_AVC_Project/commit/a1fac03f389ea6a8627d4d17c14c9a72e287c2f5)

```
//take picture
//init var storing the total amount of white pixels we fine - totalWhitePixels
//init var storing the index of all the white pixels we find - totalWhiteIndexes
//for loop init y value, to make it in the centre, while the x value is the one that changes, so it'll scan along the centre row. 
//get each pixel in the centre horizontal row. Use the getPixel to get RGB vals 
//If all those are above 250 (play around with that one)
	//add the index of whatever white is at to that var its being stored in
	//add one to a variable that counts the amount of ones (var++)
//close for loop
//calc the amount of 1's for the total line
//calc the avg amount of 1's based on the indexes (indexes/1's)
	//EXAMPLE: so, you've got three 1's there, so add each of where you saw each 1 (the index of the 1), and divide by the amount of 1's you saw. This value needs to be the new centre.
//Calculate the distance between the average we just worked out and the centre pixel. If the avg is 80, but the centre is 75, then we need to move 5 pixels.

//Move the robot

//Play around with this one, just to see how it works.

//Change the speed of the wheels based on that difference
	//We could divide the difference by the absolute difference. This would give us 1 or -1. Or 0, I guess. 
	//The robot would then turn based on whatever number it is.

	//Use the equations Aruthur gave us 
	//Vright = v_go + dv
	//Vleft = v_go - dv
	//dv = the difference btwn L&R
```