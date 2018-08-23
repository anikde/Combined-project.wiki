# Build / Compile with CMake

This is created as a C++ project. However, it is mostly plain C for now.

The places where you will code is marked with `// TODO`.
We will create few header (*.h) and source files (*.cpp / *.c) in which our algorithms will be stored.
`myMain.cpp` can be viewed as an external file which tries to use the functions we develop in the sources.

We shall use [CMake](https://cmake.org/) to configure the build system.

Make sure you are on the correct branch (of git) and on the root directory of the project. Create a new folder `build` (if that does not exist) using command `mkdir build`. The project root directory should now contain:
```
*.cpp           // some source files
*.h             // some header files
build\          // build directory in which we will compile and the executable will be generated
CMakeLists.txt  // configuration file for building/compiling
myMain.cpp      // the file that contains main() 
README.md
```
Header files will contain documentation of the declared function which will have to be implemented in the corresponding source file. The source file will have `// TODO` written where new code should be place as per the function requirement.

From inside build directory (`cd build`), build the program.
```
cmake ..
make
```
There should be a binary file if `make` succeed without any error.
List all the files using `ls` or `ls -al`. 

Run the binary executable `./<executable-file>`

In case `<executable-file>` is not an executable, you can make it executable by:
```
chmod +x <executable-file>
```
Once you are done, commit and [push to github](https://github.com/anikde/Combined-project/wiki/Git-Basics). 
