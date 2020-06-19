If you simply want to run the program without editing too much of the code, then your primary focus is the `Launch` folder. But first, download the repository by Clicking the green button on the right.

Inside the Launch Folder, it should contain two executables, `server3.exe` and `robot.exe`. The only file you need to edit is `config.txt` which essentially just changes which maze should be used when you run the program. To change it, change the `core.txt` to either `completion.txt` or `challenge.txt`. 

Save and exit.

![config.txt](https://cdn.discordapp.com/attachments/354906420824768523/723079904153042964/config.PNG)

Then simply double click/run `server3.exe` » `robot.exe` in this specific order. This essentially sets up the server for the robot to connect to in your local machine. If a dialog pops up, click allow.

Open **server3.exe** then **robot.exe**

![exe.png](https://cdn.discordapp.com/attachments/354906420824768523/723081117154148352/exe.PNG)
## For Developers
**Pre-Requisites**
* Install a C++ Compiler, we recommend the latest version of MingW.
* Install Geany, currently the instructions are meant for Geany users.
> If you use a different editor, it should support the creation of makefiles.

Once that is all done, download the `AVC_robot` and `AVC_server` folders from the repository.