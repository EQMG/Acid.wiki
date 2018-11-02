# About
Setup for a game using Acid allows for a lot of freedom, this guide will show one way to create a game project. This guide will assume you understand basic git commands and have a IDE of choice already set up (if you can compile and run Acid tests you will be good).

All steps here will be followed here: https://github.com/mattparks/Acid-Guide

# Git
* First start with a new git repository
* Clone your empty repository somewhere easy to remember, I will be using my desktop.
* Acid will be used as a submodule, to initialize it run: `git submodule add https://github.com/Equilibrium-Games/Acid Libraries/Acid` and `git submodule update --init --recursive`.

# CMake
We will need 3 CMake files, one to manage the project, one to find Acid, and one for game sources.

* [CMakeLists.txt](https://github.com/mattparks/Acid-Guide/CMakeLists.txt)
* [Libraries/FindAcid.cmake](https://github.com/mattparks/Acid-Guide/Libraries/FindAcid.cmake)
* [Sources/CMakeLists.txt](https://github.com/mattparks/Acid-Guide/Libraries/Sources/CMakeLists.txt)

# Sources
To test if Acid is building and linking you can write a simple hello world Main.cpp file (reload cmake when adding files). if everything is working correctly it will link and run, if you are using the Main file provided on Github you will need to follow the next step otherwise assets will not be found.

# Resources
Resources in Acid are found by registered paths, for development symbolic links to these paths are created (Scripts/link-resources.sh does this in Acid). Because we want to have our own resources, while still having access to Acid resources, we will have two symbolic links in our Binaries (Resources/Engine and Resources/Game). We will create a script to automate the creation of these links.

* [Scripts/link-resources.bat](https://github.com/mattparks/Acid-Guide/Scripts/link-resources.bat)
* [Scripts/link-resources.sh](https://github.com/mattparks/Acid-Guide/Scripts/link-resources.sh)

# Update Acid
If Acid has been added to your game as a submodule it and any other submodule can be updated and forced to master using these three git commands.

```git
git submodule foreach git fetch origin
git submodule foreach git reset --hard origin/master
git submodule foreach git pull origin master
```