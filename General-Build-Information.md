# Introduction

This page presents general steps and requirements to build the Pharo-VM.

# Dependencies

You can check with the [specific platform dependencies](https://github.com/pharo-project/pharo-vm/wiki), but generally for building the VM it is required the following set of tools:

- A working Pharo
- CMake (at least version 3.7.2)
- CLang 
- Binutils (make and friends) 
- wget
- unzip
- automake
- libtool

# Steps

Once you've installed the dependencies, here are the building steps. 

> Don't forget to check the GitHub repository, replace `pharo-project` with your username if you've forked.

> If `cmake` command fails due to missing dependencies, re-try adding the parameter `-DPHARO_DEPENDENCIES_PREFER_DOWNLOAD_BINARIES=TRUE` at the end.


```smalltalk
$ git clone git@github.com:pharo-project/pharo-vm.git
$ cmake -S pharo-vm -B build
$ cd build
$ make install
```
