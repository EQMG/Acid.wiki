# About
Setup for a game using Acid allows for a lot of freedom, this guide will show one way to create a game project. This guide will assume you understand basic git commands and have a IDE of choice already set up (if you can compile and run Acid tests you will be good).

# Git
* First start with a new git repository, all steps here will be followed here: https://github.com/mattparks/Acid-Guide
* Clone your empty repository somewhere easy to remember, I will be using my desktop.
* Acid will be used as a submodule, to initialize it run: `git submodule add https://github.com/Equilibrium-Games/Acid Libraries/Acid`.

# CMake
We will be creating 3 cmake files, one to manage the project, one to find Acid, and one for game sources.

# Sources

# Resources
Resources in Acid are found by registered paths, for development symbolic links to these paths are created (Scripts/link-resources.sh does this in Acid). Because we want to have our own resources, while still having access to Acid resources, we will have two symbolic links in our Binaries (Resources/Engine and Resources/Game). We will create a script to automate the creation of these links.

## Scripts/link-resources.bat
```bat
cd ../

mkdir Build\Debug\bin\Resources

mklink /J Build\Debug\bin\Resources\Engine Libraries\Acid\Resources
mklink /J Build\Debug\bin\Resources\Game Resources
mklink /J Build\Release\bin\Resources\Engine Libraries\Acid\Resources
mklink /J Build\Release\bin\Resources\Game Resources
mklink /J Build\RelWithDebInfo\bin\Resources\Engine Libraries\Acid\Resources
mklink /J Build\RelWithDebInfo\bin\Resources\Game Resources

mklink /J Build\Sources\Resources\Engine Libraries\Acid\Resources
mklink /J Build\Sources\Resources\Game Resources
```

## Scripts/link-resources.sh
```sh
cd ../

SCRIPTPATH="$( cd "$(dirname "$0")" ; pwd -P )"
mkdir ${SCRIPTPATH}/Build/Debug/bin/Resources
ln -s ${SCRIPTPATH}/Libraries/Acid/Resources ${SCRIPTPATH}/Build/Debug/bin/Resources
ln -s ${SCRIPTPATH}/Resources ${SCRIPTPATH}/Build/Debug/bin/Resources/Game
ln -s ${SCRIPTPATH}/Libraries/Acid/Resources ${SCRIPTPATH}/Build/Release/bin/Resources
ln -s ${SCRIPTPATH}/Resources ${SCRIPTPATH}/Build/Release/bin/Resources/Game
ln -s ${SCRIPTPATH}/Libraries/Acid/Resources ${SCRIPTPATH}/Build/RelWithDebInfo/bin/Resources
ln -s ${SCRIPTPATH}/Resources ${SCRIPTPATH}/Build/RelWithDebInfo/bin/Resources/Game
```