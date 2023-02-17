This page explain several variants to build the VM on Windows and their nuances.

# Table of Contents

- [Building in Windows (Using Cygwin)](#building-in-windows-(using-cygwin))
- [Building in Windows (using Visual Studio)](#building-in-windows-\(using-visual-studio\))
- [Building with Visual Studio 16 (2019) and CMake](#building-with-visual-studio-16-(2019)-and-cmake)
  - [Configure the Build](#configure-the-build)
- [Microsoft's Clang-cl vs MSVC compiler](#microsoft's-clang-cl-vs-msvc-compiler)
- [Building for ARM64 on the Surface Pro X using Windows x86 emulation](#building-for-arm64-on-the-surface-pro-x-using-windows-x86-emulation)

## Building in Windows (Using Cygwin)

This tool should be installed, and the following Cygwin packages are needed:

- cmake
- mingw64-x86_64-clang
- zip
- unzip
- wget
- curl 
- make
- git
- libtool

To automate the Cygwin installation process there is `scripts\installCygwin.ps1` which downloads and installs a chosen version of cygwin and mingw for a given architecture. For example the following installs the latest `Cygwin (64 bit)` and `mingw64-x86_64-clang` compiler:
```
.\scripts\installCygwin.ps1 setup-x86_64.exe x86_64
```
Do not forget to set the execution policy to `Unrestricted` (from the Admin PowerShell) in order to being able run the `ps1` script:
```
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
````

Bulding the VM:
```bash
$ cmake .
$ make install
```

The VM is built from generated code and code written by hand.
The generated code is the result of converting Smalltalk code into C.
This conversion is performed during the *cmake* process. 

This will generate the VM in *build/dist/*

## Building in Windows (using Visual Studio)

- All the builds in this page have been tested by using pre-generated sources.
- Sources were generated on a *nix or osx environment by doing `cmake -S . -B build -DFLAVOUR=SOME_FLAVOUR` and `cmake --build build --target generate-sources`, and using the corresponding flavour.

**TODO:** document better how to generate sources in another page.

## Building with Visual Studio 16 (2019) and CMake

> Disclaimer: Windows Builds using clang-cl and MSVC have only been tested without FFI support nor Networking support.
> Also, we have only tested on Windows ARM64 support the non-JIT build.
> ARM64 support is already in beta for Unix Systems
> These will be added in a next iterations

Compiling on windows is as easy as importing the project in visual studio.
The VM repository contains already the `CMakeSettings.json` file with base configurations to build (for msvc and clang-cl compilers).

You just need to select your desired configuration

![image](https://user-images.githubusercontent.com/708322/99086872-67cc5d00-25ca-11eb-80a7-cac7aec31127.png)

And hit `Build > Build All`.

![image](https://user-images.githubusercontent.com/708322/99087024-92b6b100-25ca-11eb-9abc-d457ff4871bd.png)

If everything went ok, you can build the Pharo VM package by clicking on `Build > Install Pharo VM`.
This will generate the package in the build directory, inside `build\dist\Debug`.

### Configure the Build

The build has many options and configurations that can be changed visually from the Visual Studio IDE.
Go to the `Manage Configurations` option, and edit the CMake variables with your options.

![image](https://user-images.githubusercontent.com/708322/99087773-72d3bd00-25cb-11eb-9a6c-8e4fc54104da.png)
![image](https://user-images.githubusercontent.com/708322/99087920-9dbe1100-25cb-11eb-9c2d-6cdf47029dbe.png)

For a detailed explanation about the options, see [Pharo CMake Configuration Options](cmake-configuration-options).

## Microsoft's Clang-cl vs MSVC compiler

When using Windows nowadays, there is kind of a salad of compilers and build systems. We use CMake to try to standarize this a bit, as CMake is a pretty mature and portable build system, with good support in many systems and IDEs.

The question that remains is that one of what compiler to use in Windows, now supporting the traditional MSVC, clang-cl and gcc.
GCC on windows is mostly used for its linux subsystem and MinGW support. Clang-cl is, as explained in [here](https://clang.llvm.org/docs/MSVCCompatibility.html):

> clang-cl, a driver program for clang that attempts to be compatible with MSVC’s cl.exe.

Clang-cl builds do work with the standard CMake configuration.

MSVC requires to enable `FEATURE_COMPILE_INLINE_MEMORY_ACCESSORS` because of a pre-processor error we hit MSVC when defining the `longAt` & family macros. The option `FEATURE_COMPILE_INLINE_MEMORY_ACCESSORS` forces the definition of `longAt` & friends as normal functions instead of macros to make it work. It is still an open question whether this has an impact on performance or not.

## Building for ARM64 on the Surface Pro X using Windows x86 emulation

> Disclaimer: all this has been tested from a Surface Pro X Windows 10 machine, using Visual Studio 16

Windows has by default support for compiling for ARM devices using MSVC-arm and MSVC-arm64 compilers.
For more details on ARM64 support for windows, check out:
https://blogs.windows.com/windowsdeveloper/2018/11/15/official-support-for-windows-10-on-arm-development/

As for the moment I'm writing this document, Visual Studio lacks still support to manage configurations for ARM64, although CMake does support it. Compiling for ARM64 can be done from the command line as follows:

```bash
$ cmake path\to\project\ -G "Visual Studio 16 2019" -A ARM64 -DFEATURE_SOCKETS=FALSE -DWITHOUT_DEPENDENCIES=TRUE -DGENERATE_SOURCES=FALSE -DFEATURE_FFI=FALSE -DGENERATED_SOURCE_DIR=Stack64 -DFEATURE_COMPILE_GNUISATION=FALSE -DFLAVOUR=StackVM
$ cmake --build . --config Release
```

Notice also that running the ARM64 VM needs to be compiled in Release mode. Somehow, Visual Studio on the Surface Pro X does seem to have some problem with the Debug builds, linking the VM with dlls that cannot be found at runtime. Several "workarounds" are posted on forums online, but I did not want to pollute this documentation with them, with the hope of having them resolved as soon as Visual Studio ARM64 support evolves.