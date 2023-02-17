# Table of Contents

- [Introduction](#introduction)
- [Building the Virtual Machine](#building-the-virtual-machine)
  - [Different VM Configurations](PharoVM-Versions)
  - [Build Options](CMake-Configuration-Options)
  - [Development Flow](Dev-flow)
  - Building in Different Platforms
    - [General Build Information](General-Build-Information)
    - Windows Build Information
      - [Building on Windows](Building-on-Windows)
    - OSX Build Information
      - [Compiling OSX third party dependencies](Building-OSX-ARM64-Third-Party-Dependencies)
      - [Building in OSX](Building-in-OSX)
    - Linux Build Information
      - [Building in Linux](#building-in-linux)
      - [Open Build Service](Pharo-on-Open-Build-Service)
      - [Installing Pharo into Linux Distributions](Installing-Pharo-into-Linux-distributions)
      - [Cross Compiling ARM64 in Ubuntu](Crosscompiling-ARMv8-in-Ubuntu)
      - [Cross Compiling ARM32 in Ubuntu](Crosscompiling-ARMv7-in-Ubuntu-for-Rasbian)
      - [Compiling in Manjaro ARM64](Compiling-in-Manjaro-ARM64)
      - [Compiling in Fedora](Compiling-in-Fedora)
      - [Compiling in Debian](Compiling-in-Debian)
      - [Compiling in Ubuntu/Mint](Compiling-in-Ubuntu)
      - [Compiling i686 third party dependencies](Building-Linux-i686-(32bits)-Third-Party-Dependencies)
      - [Compiling ARM64 third party dependencies](Building-Linux-ARM64-Third-Party-Dependencies)
      - [Compiling ARM32 third party dependencies](Building-Linux-ARM32-Third-Party-Dependencies)
  - [Troubleshooting](#troubleshooting)
- [Developer documentation](#developer-documentation)
- [Documentation](#documentation)
- [How to contribute](How-to-contribute)

# Introduction

Welcome to the Pharo VM wiki!
This is a continuation of the work in Opensmalltak-VM.

# Troubleshooting

In case of problems with the build, please tell us including the following things: 

- Command executed
- CMakeFiles/CMakeOutput.log
- CMakeFiles/CMakeError.log
- CMakeCache.txt
- If you are using windows, please include the output of ```cygcheck -s ```

# Developer documentation

- [Simulation Environment](Simulation-Environment)
- [Slang](Slang)
- [JIT compiler](JIT)
- [Debugging - GDB](gdb)
- [Debugging Windows ARM64 builds with Visual Studio](Debugging-ARM64-on-Windows-with-Visual-Studio)
