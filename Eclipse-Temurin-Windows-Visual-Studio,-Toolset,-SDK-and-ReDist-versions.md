This document lists the Eclipse Temurin Windows Visual Studio, Toolset, SDK and ReDist versions used for specific releases:

## Visual Studio Compiler Toolset

* Current
  - jdk-17.0.17+, jdk-21.0.9+, jdk-25.0.1+
    - [Visual Studio 2022 LTSC 17.12.12](https://download.visualstudio.microsoft.com/download/pr/8eb6bd5d-4ec9-4328-a0e7-f59e7e51fdca/9b748c66ba6a2b22f346cc113f354ded3b202b53a109fff93111167741acb6c1/vs_BuildTools.exe) containing Toolset 14.42.34433
  - jdk8, jdk-11
    - [Visual Studio 2022 LTSC 17.7.3](https://download.visualstudio.microsoft.com/download/pr/1d66edfe-3c83-476b-bf05-e8901c62ba7f/bac71effb5a23d7cd1a81e5f628a0c8dcb7e8a07e0aa7077c853ed84a862dceb/vs_BuildTools.exe)  containing Toolset 14.37.32822

* History
  - (Up to)jdk-17.0.16, (Up to)jdk-21.0.8, jdk-25.0.0
    - [Visual Studio 2022 LTSC 17.7.3](https://download.visualstudio.microsoft.com/download/pr/1d66edfe-3c83-476b-bf05-e8901c62ba7f/bac71effb5a23d7cd1a81e5f628a0c8dcb7e8a07e0aa7077c853ed84a862dceb/vs_BuildTools.exe) containing Toolset 14.37.32822


## Windows ReDist DLL "DevKit" (Introduced Oct'2024)

* Current
  - "runtime" DLLs (msvcp140.dll, vcruntime140.dll, vcruntime140_1.dll) from [Visual Studio 2022 version 17.10.3](https://download.visualstudio.microsoft.com/download/pr/165d4174-7d65-4baa-83d5-4652a3e56211/a49591fd4681fe829011c6d55c189fdefae51a7e1a86be1ac11f43a1a52d9ad7/vs_BuildTools.exe) containing Toolset 14.40.33807
  - "UCRT" DLLs from [Windows 11 SDK 10.0.26100.1742](https://go.microsoft.com/fwlink/?linkid=2286561)

## For reference:

* Visual Studio 2022 Downloads : https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-history#fixed-version-bootstrappers
  - VS2022 BuildTools 'Interactive' Install command:

 `vs_BuildTools.exe --nocache --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --includeOptional --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.VC.Tools.ARM64 --add Microsoft.VisualStudio.Component.VC.ATL.ARM64 --add Microsoft.VisualStudio.Component.VC.MFC.ARM64`
* Windows SDK Downloads : https://developer.microsoft.com/en-us/windows/downloads/windows-sdk
* Doc on how to create ReDist DLLs "DevKit" : https://github.com/adoptium/temurin-build/blob/master/docs/CreateWindowsReDistDevKit.md

 