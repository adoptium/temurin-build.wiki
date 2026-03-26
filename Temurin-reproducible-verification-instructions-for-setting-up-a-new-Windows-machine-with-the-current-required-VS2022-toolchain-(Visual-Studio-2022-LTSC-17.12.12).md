The current Windows Visual Studio 2022 compiler toolchain for building Temurin jdk-21+ is 'Visual Studio 2022 LTSC 17.12.12'. ([current version info](https://github.com/adoptium/temurin-build/wiki/Eclipse-Temurin-Windows-Visual-Studio,-Toolset,-SDK-and-ReDist-versions#visual-studio-compiler-toolset)).

****Note: Please note the current Windows "ReDist" DevKit is based on an earlier VS2022 version, if you have just created the "ReDist" DevKit, please ensure you completely remove it following the instructions below in point 1.****

As part of preparing for a "Temurin reproducible verification", you will need a clean Windows x64 machine, and follow these instructions to install the required current Windows Visual Studio 2022 compiler toolchain : 
1. Uninstall any existing Microsoft Visual Studio components from your build machine, including:

 - Microsoft Visual Studio VS2022(or any other versions)
 - Microsoft Visual Studio Installer
 - Microsoft C++ <year..year> Redistributables (There is usually two packages that need removing)
 - Windows Software Development Kit
 - Windows SDK Addon

****Then "Restart" your Windows machine.****

2. Download "Build Tools" installer from Microsoft for version 'Visual Studio 2022 LTSC 17.12.12' : Open a "Windows Command Prompt" and run :
```
curl -LO https://download.visualstudio.microsoft.com/download/pr/8eb6bd5d-4ec9-4328-a0e7-f59e7e51fdca/9b748c66ba6a2b22f346cc113f354ded3b202b53a109fff93111167741acb6c1/vs_BuildTools.exe
attrib +x vs_BuildTools.exe
```
3. Run the "Build Tools" installer interactively using the command : 
```
.\vs_BuildTools.exe --nocache --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --includeOptional --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.VC.Tools.ARM64 --add Microsoft.VisualStudio.Component.VC.ATL.ARM64 --add Microsoft.VisualStudio.Component.VC.MFC.ARM64
```
4. Allow the Build Tools installer to download the necessary packages from Microsoft and install, this may take some time..
5. Having completed this installation the Windows machine is now setup for performing future "Temurin reproducible verifications" that are using this version of the VS2022 toolchain.
