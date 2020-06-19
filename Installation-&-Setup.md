The `Launch` folder is the compiled version of `robot.cpp` and `server3.cpp` combined in one folder so you do not need to compile the code yourself. i.e. If you simply want to run the program without editing too much of the code, then your primary focus is the `Launch` folder. But first, download the repository by Clicking the green button on the right.

Inside the Launch Folder, it should contain two executables, `server3.exe` and `robot.exe`. The only file you need to edit is `config.txt` which essentially just changes which maze should be used when you run the program. To change it, change the `core.txt` to either `completion.txt` or `challenge.txt`. 

Save and exit.

![config.txt](https://cdn.discordapp.com/attachments/354906420824768523/723079904153042964/config.PNG)

Then simply double click/run `server3.exe` » `robot.exe` in this specific order. This essentially sets up the server for the robot to connect to in your local machine. If a dialog pops up, click allow.

Open **server3.exe** then **robot.exe**

![exe.png](https://cdn.discordapp.com/attachments/354906420824768523/723453085619322900/exe.PNG)

> Note: there is `robot-challenge.exe`. This exe can be run when you want to change the maze file to challenge, as `robot.exe` itself cannot do it.
## For Developers
### Windows
**Pre-Requisites**
* Install a C++ Compiler, we recommend the latest version of MingW.
* Install Geany, currently the instructions are meant for Geany users.
> If you use a different editor, it should support the creation of makefiles.

**Setup:**

* Download or Clone the repository - Then Extract to an empty Folder. The zip should contain `AVC_robot` and `AVC_server` folders.
> Note: these are the only folders you need to change and mess with.
* If SFML is not present (it should be) - Download SFML library from the project page or here » https://www.sfml-dev.org/download/sfml/2.5.1/
* Extract to the same folder and rename to SFML. (However, it does not have to be in the same folder).

![EmptyProject](https://lh5.googleusercontent.com/z3xvZwwopRylHuXKCsyQJz5pIBKZG60AXg5vn4mq9MexZfbEkC5b0Cio3UgjjVXRohzpR6ejYeBwLMBT6lw3GhKfuuMogRC9rDgCDrkbLFFEdv9McmVmSeejXdBGgmrzN0dqncQS)

* Open Geany and navigate into the `AVC_robot` folder and open `robot.cpp` and its corresponding `makefile`, do the same for AVC_server. (`server3.cpp` and its `makefile`).
> Note: That each folder has its own `makefile`, make sure you order it.
The Geany editor should then look like this
![geanyopen](https://lh5.googleusercontent.com/1L5gWopaht21KKcoijESYeNCTXwy7P_UapNDZ7Q77w1MiFT131-_YBshq44VRH91-smrnRYDdfryKJ0U9rUXs4zJgzcywQPcI_RSxXi7xwiLkUxTV6UknZkMfyN9RzOvCfZrfP9R)

* Select the `makefile` for `robot.cpp` and replace the code with this version (if it is not already the same)
```
INCLUDE = -I F:\Coding\C++_Projects\Project3\SFML\include
LIBS = -L F:\Coding\C++_Projects\Project3\SFML\lib 
robot.exe: robot.o 
	g++ $(LIBS) -o robot robot.o -lsfml-window  -lsfml-graphics -lsfml-system -lsfml-network 
robot.o: robot.cpp 
	g++  -c $(INCLUDE) robot.cpp
```
* Ensure you grab the File Path for the following flags  

`INCLUDE = -I` `F:\Coding\C++_Projects\Project3\SFML\include)` **Only Change This**

`LIBS = -L` `F:\Coding\C++_Projects\Project3\SFML\lib` **Only Change This**

* Do the same for the `makefile` that corresponds with `server3.cpp`. The `INCLUDE` and `LIBS` should remain the same, however for everywhere you see `robot`, you switch with `server3`.
```
INCLUDE = -I F:\Coding\C++_Projects\Project3\SFML\include
LIBS = -L F:\Coding\C++_Projects\Project3\SFML\lib 
server3.exe: server3.o 
	g++ $(LIBS) -o server3 server3.o -lsfml-window  -lsfml-graphics -lsfml-system -lsfml-network 
server3.o: server3.cpp 
	g++  -c $(INCLUDE) server3.cpp
```
**Double Check the last two steps, and make sure you are editing the right `makefile` for each folder**

* Then head into `set-build-commands` at the top of the editor and type this `mingw32-make` into the `make` placeholder .

![setbuild](https://lh4.googleusercontent.com/goDy_wD5PNDMc9o41an1zz-gm-M8tOFDAABcaZ9o66bgz4MRdJLgysbKRVco9hNe6PuQWZXtSDt7z2ioH1a-K2Cvea6IzXPpmx2sNnc)
![mingw32](https://lh4.googleusercontent.com/HR7Ug5qVjKCBAxLGVBCgN2Judl30dsfj26Dp0esr0VzlJfvlrA14YlR9ZGij4nLiDM-DDwlrMYSVORsglPd4aZOR9oPpSEcr82t5x2Q)

* Select `robot.cpp` Then Click `make-all` under the build button. You can do the same for `server3.cpp` but you only need to do this once as `robot.cpp` is the only one getting changed.

![make](https://cdn.discordapp.com/attachments/354906420824768523/723458290054332486/make.PNG)

If done correctly you should see the console output as:

![robotmake](https://lh5.googleusercontent.com/bUfwjYEyIJOVK3RPSBFzveBxtiAeO8sAU2CfdPjM3YQODRmtzV0nPIu8LHhnaF2sJVrSQHrAygQLxo1ilLai9Ar6ubQFV1svSwXe35I) ![server3make](https://lh3.googleusercontent.com/hvRwQ8s4Bikh7-76n22RA3PrF0m2-1VbSbxtF7n5gjSE8yUjQdTBqiLCAc4W4a5E1zoxOhtoMJQNk4b0xaLSMCi6ihd8MwH6xTJX5VhqHhl0_vGRjzwNCkKRS9CFd4vx6HGBsNpo)

* To run, just execute `server3.cpp` first before `robot.cpp` in the Geany editor, or go into each `AVC_robot` and `AVC_server3` folder and do it the same way as the first instructions.

### Mac