## Note
If you are familiar with cmake and build systems in general, feel free to ignore these instructions and build in any way you see fit. This library doesn't require any special linking and only uses pieces of the C++ and C standard library, so most compilers should work just fine.

Tested compilers include: Mingw, GCC(linux), MSVC(using cmake and visual studio). If you wish to use another compiler, you may need to make some modifications to the source code, but most compilers should be usable with a little work. Mingw and GCC are the recommended compilers for this project.

### Prebuilt binaries:
See the [releases page](https://github.com/Cattimus/x_to_json/releases) for the latest available build if you do not wish to build from source. However, this page may be significantly behind the current most updated version and may not work properly on your particular environment. It is recommended to build from source to ensure the best compatibility.

## MSVC instructions:
### Requirements:
- cmake of version 3.15 or higher
- visual studio installed

### Instructions:
1. Navigate to the folder that contains the x_to_json project files
2. Create a folder named "build" or something similar
3. Navigate to the build folder created in the previous step
4. To generate project files for visual studio, run `cmake ..`
5. To build the project, open the "build all" project file and select your desired build type in visual studio, then select "build"
6. Extract the required files from the plate of spaghetti visual studio serves you

## Mingw instructions:
### Requirements:
- cmake of version 3.15 or higher
- mingw installed

### Instructions:
1. Navigate to the folder that contains the x_to_json project files
2. Create a folder named "build" or something similar
3. navigate to the build folder created in the previous step
4. To generate build files for Mingw, run `cmake -G "MinGW Makefiles" ..`
5. To build the project, run `mingw32-make` (don't worry, despite the name this does build a 64 bit binary)
6. The resulting x_to_json folder contains all the necessary files

## Linux instructions:
### Requirements
- g++ installed
- cmake installed

### Instructions
1. Navigate to the folder that contains the x_to_json project files
2. Create a folder named "build" or something similar
3. Navigate to the build folder created in the previous step
4. To generate build files, run `cmake ..`
5. To build the project, run `make`
6. The resulting x_to_json folder contains all the necessary files