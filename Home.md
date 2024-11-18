# Introduction

Welcome to the Pharo VM wiki! This is a continuation of the work in Opensmalltak-VM. Here you will find information about configuring and building the Virtual Machine.

# Table of Contents

- [Repository Branches](Repository-Branches)
- [Build and Release Artifacts](About-Build-and-Artifacts)
- Building the Virtual Machine
  - [Flavors](Flavors)
  - [Different VM Configurations](PharoVM-Versions)
  - [Build Options](CMake-Configuration-Options)
- Building in Different Platforms
  - [General Build Information](General-Build-Information)
  - [Detailed Build Guide](Detailed-Build-Guide)
  - [Detailed Development Guide](Detailed-Development-Guide)
  - Windows Build Information
    - [Building on Windows](Building-on-Windows)
  - OSX Build Information
    - [Compiling OSX third party dependencies](Building-OSX-ARM64-Third-Party-Dependencies)
    - [Building in OSX](Building-in-OSX)
  - Linux Build Information
    - [Open Build Service](Pharo-on-Open-Build-Service)
    - [Installing Pharo into Linux Distributions](Installing-Pharo-into-Linux-distributions)
    - [Cross Compiling ARM64 in Ubuntu](Crosscompiling-ARMv8-in-Ubuntu)
    - [Cross Compiling ARM32 in Ubuntu](Crosscompiling-ARMv7-in-Ubuntu-for-Rasbian)
    - [Compiling in Manjaro ARM64](Compiling-in-Manjaro-ARM64)
    - [Compiling in Fedora](Compiling-in-Fedora)
    - [Compiling in Debian](Compiling-in-Debian)
    - [Compiling in Ubuntu/Mint](Compiling-in-Ubuntu)
    - [Compiling in NixOS](Compiling-in-NixOS)
    - [Compiling i686 third party dependencies](Building-Linux-i686-(32bits)-Third-Party-Dependencies)
    - [Compiling ARM64 third party dependencies](Building-Linux-ARM64-Third-Party-Dependencies)
    - [Compiling ARM32 third party dependencies](Building-Linux-ARM32-Third-Party-Dependencies)
- [Troubleshooting](Troubleshooting)
- [Continuous Integration](Continuous-Integration)
- [Developer documentation](#developer-documentation)
  - [Source Directory Structure](Source-Directory-Structure)
  - [Simulation Environment](Simulation-Environment)
  - [Slang](Slang)
  - [Structure of a Pharo Image](https://github.com/pharo-project/pharo-vm/wiki/What-is-a-Pharo-image-and-how-is-it-created)
  - [Structure of the memory](https://github.com/pharo-project/pharo-vm/wiki/How-is-Pharo-memory-structured-when-an-image-is-open-%3F)
  - [Process Scheduling](https://github.com/pharo-project/pharo-vm/wiki/Process-Scheduling)
  - [Garbage Collection](https://github.com/pharo-project/pharo-vm/wiki/Garbage-collector)
  - [Interpreter](https://github.com/pharo-project/pharo-vm/wiki/Bytecode-Interpreter
  - [JIT compiler](JIT-Compiler)
  - [Machine Code Cache](Machine-Code-Cache)
  - [Debugging - GDB](gdb)
  - [Debugging - WinDBG (Windows)](Debugging-WinDBG)
  - [Debugging Windows ARM64 builds with Visual Studio](Debugging-ARM64-on-Windows-with-Visual-Studio)
- [How to contribute](How-to-contribute)
- [Glossary](Glossary)

- [Releasing a new version](Releasing-a-new-version)
