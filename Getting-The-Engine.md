Currently there is no pre-built binaries for the engine. So you need to clone the repository and build using visual studio. And the engine currently only builds on Windows and using [Visual Studio](https://visualstudio.microsoft.com/downloads/)
 
## Prerequisites
* [Git](https://git-scm.com/)
* [Premake](https://github.com/premake/premake-core)

You can use the links below to directly download premake and git. And make sure you add premake and git to your path

## Steps to build the engine
* Use this command `git clone --recurse-submodules https://github.com/preversewharf45/2DEngine` to clone the reopsitory
* Once cloned, go into the 2DEngine directory and run `GenerateProject.bat`
* Now open the generated `2DEngine.sln` and build using Visual Studio
* You can find the built binaries in the `bin/{configuration}/Engine` folder along with the necessary files

## Links
* [Git binaries](https://git-scm.com/download/win)
* [Premake binaries](https://github.com/premake/premake-core/releases/download/v5.0.0-alpha14/premake-5.0.0-alpha14-windows.zip)

Note that these links may be broken and/or outdated 