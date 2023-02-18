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

- Once you've installed the dependencies, here are the building steps (don't forget to replace "pharo-project" with your username if you've forked the repository):

```smalltalk
$ git clone git@github.com:pharo-project/pharo-vm.git
$ cmake -S pharo-vm -B build
$ cd build
$ make install
```
