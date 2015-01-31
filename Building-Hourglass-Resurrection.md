Introduction
------------
So, you want to help? Or do you simply want to see if the new-and-improved project actually works at all? Either way, the project is not yet stable enough to make distributing the executable and DLL worthwhile. As such, you're going to have to make your own.

Tools
-----
You'll need two things to build Hourglass Resurrection:
- Git Bash (a GUI variant is also fine)
- Visual Studio 2010 SP1 (Visual Studio 2012 in compatibility mode for 2010 might also work.)

Getting the source
------------------
From command line in Git Bash, run the following command:  
`git clone https://github.com/Hourglass-Resurrection/Hourglass-Resurrection.git`

If you're running a GUI enhanced Git, locate the clone-function in the menu, and copy the URL from the above statement only.

Building
--------
Now that you have the source code, it's time to compile it. First of all, locate the Hourglass-Resurrection.sln file in the project root and open it. Then, make sure wintaser is set as the startup project. It should be in bold. If it is not, right click and select Set as Startup Project.

After that, right click the wintaser project again, select Properties, and go to the Debugging page. Change Working Directory to `$(SolutionDir)$(IntDir)` or Hourglass-Resurrection will not run properly when launched through Visual Studio.

After that, select Build -> Build Solution (ctrl+shift+B) to build the executable and DLL, or Debug -> Start Debugging (F5) to start running Hourglass-Resurrection!
