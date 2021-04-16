__Spatula__ is a part of [Utensil](https://www.github.com/Finxx1/utensil/wiki). It is a command line tool that essentially functions as the create project button of an IDE. It sets up directories based on a config file located at `/opt/utensil/bin/`.

# Usage
> utensil spatula [ProjectName]
# Default settings
Spatula's default settings make a new folder called [ProjectName]. In this folder, two other folders are made, `bin` and `src`. As well as folders, there is also a `makefile` made. In `src`, the main C file is created, with some boilerplate code.