Welcome to ztrace

# Motivation

This is a minimalistic / proof-of-concept raytracer and educational code. That is (1) educational for my person, just to do some coding once in a while and (2) may be educational for you, checking out how a raytracer works in principal. Currently, the project is undergoing some heavy refactoring. In the future (after I feel the code is useable again), I will continue adding new stuff.

# Plan / next steps

1. Refactor code to be readable
1. Add documentation where needed
1. New features:
 * Add new types of objects (triangles, ...)
 * Add textures
 * Add read-function for pm3d files
1. Long-term: want to add raytracing support for gaseous phase
 * Schlieren imagery
 * Chemiluminescence

# Prerequirements

1. Compiler with C++14 support (Clang, Gcc, MSVC (Visual Studio 2015) are tested)
1. [googletest](https://github.com/google/googletest) for testing

# Visual Studio

Project is managed using CMake for cross-platform use. This means, that Visual Studio project files are created using CMake itself. Please acquire CMake for Windows and in PowerShell type 

cmake -G "Visual Studio [VER] [ARCH]" [SOURCE-DIR]
