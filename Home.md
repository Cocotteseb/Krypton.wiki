# Installation

The Krypton Components fully support design time (thanks to the work of ComponentFactory)
I'll describe here the simple way to install Krypton on your dev workstation.

1 Download the source code and open it in Visual Studio in Administrator mode.
2 Rebuild All on the the solution. There is a post-build event that register all the projects (including the Design one) into the GAC (Global Assembly Cache). 

    "$(ProjectDir)..\GacUtil.exe" -i "$(TargetPath)" /f

3 You may find me silly but reboot your computer. Believe me reboot it ! (that enables Windows to take account of the newly registrered dlls in GAC to have proper design time support)
4 In you solution just add the Krypton projects or in the toolbox, right click then choose elements and select all the Krypton components.

Okay an installer would be easier but this is how I currently work :)
Have fun !

my fork here : Install Krypton Components you have two options 1 - Run the installer and everyting is installed. 2 - Downloading the latest bits Run and register dll in GAC includeing Krypton.Design project. You can add a command like that after each successulf build. After registrerieng the dll to the gac if you want to have proper design time support, reboot you computer. I repeat (believe me or not) but reboot you computer, with SSDs our days that sould not make too much hassle, isn(it ? :) 

