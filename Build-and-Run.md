# Build And Run 

This little framework uses [SFML](https://www.sfml-dev.org/) as its foundation and it currently supports windows and macOS. 

There are multiple projects, each one inside each folder:
- [Blank Project](https://github.com/UbisoftToronto/HackersNest/tree/main/UbiGame_Blank): The most basic empty project 
- [FlappBird Project](https://github.com/UbisoftToronto/HackersNest/tree/main/UbiGame_FlappBird): Flappy Bird lookalike example

## Windows

Each project folder will contain a **UbiGame.sln** file that can be opened with [Visual Studio](https://visualstudio.microsoft.com/downloads/) (Community version is free). 

> :warning: VS2019 Community or later is needed to run the API straight from the repo, for older versions of Visual Studio, the UbiGame project configuration must be changed. UbiGame->Properties->Configuration Properties->General->Platform Toolset change this value to the VS version that you are working with.

## MacOS

The MacOS version is based on a Makefile. 

The process is the following: 

- Open a console at the project folder.
- run ```make``` to build
- run ```./output``` to run the game


> :warning: The first time the game attempts to run several permission popups might show up. Just give permission to the SMFL libraries to be executed. 

> :warning: If you are running from Terminal, permission must be granted to Terminal to consume keyboard input when not in focus.