# pd.build

The repository offers a set of script to facilitate the creation of [CMake](https://cmake.org/) project to compile [Pure Data](https://puredata.info/) externals.

***

1. [What are the dependencies?](What are the dependencies?)
2. [How to write the CMakeList?]()
3. How to compile on travis-ci
4. How to compile on ci.appveyor
5. How to upload with deken
6. What are the other projects

***

## What are the dependencies?
The build system required [CMake](https://cmake.org/) (version minimum 2.8).

## How to write the CMakeList?
* Define your standard CMake header (for example):
```cmake
cmake_minimum_required(VERSION 2.8)
set(CMAKE_SUPPRESS_REGENERATION true)
set(CMAKE_MACOSX_RPATH Off)
set(CMAKE_OSX_DEPLOYMENT_TARGET 10.4)
set(CMAKE_OSX_ARCHITECTURES "i386;x86_64")
```
* Include pd.cmake (for example):    
```cmake
include(pd.build/pd.cmake)
```

* Declare the name of the project:   
```cmake
project(name-of-my-project)
```

* Define the path to the Pure Data sources:  
```cmake
set_pd_sources(path-to-pd-sources)
```

* Set the output path for the externals:  
```cmake
set_pd_external_path(path-for-the-externals)
```

* *add_pd_external(external_project_name external_name external_sources)*   
The function adds one externals in the main project. It creates an internal project, a new target, for an external. 
 * external_project_name is the name of the project of the external
 * external_name is the name of the external
 * external_sources are the source files of the external


