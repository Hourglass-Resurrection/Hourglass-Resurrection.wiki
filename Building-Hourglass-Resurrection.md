## Introduction
So, you want to help? Or do you simply want to see if the new-and-improved project actually works at all? Either way, the project is not yet stable enough to make distributing executables worthwhile. As such, you're going to have to make your own.

## Tools
You'll need two things to build Hourglass Resurrection:
- Git
- Visual Studio 2010 SP1 (Visual Studio 2012 in compatibility mode for 2010 might also work.)

## Getting the source
TODO

## Building
Now that you have the source code, it's time to compile it. First of all, locate the Hourglass-Resurrection.sln file in the trunk folder and open it. Then, make sure wintaser is set as the startup project. It should be in bold. If it is not, right click and select Set as Startup Project.

After that, right click the wintaser project again, select Properties, and go to the Debugging page. Change Working Directory to `$(SolutionDir)$(IntDir)` or Hourglass will not run properly when launched through Visual Studio.

After that, select Build -> Build Solution (ctrl+shift+B) to create the executables, or Debug -> Start Debugging (F5) to start running Hourglass Resurrection!
