# Introduction

Compiling the VM in Manjaro is quite easy. It only requires to have all dependencies installed, and start from generated sources.
During the process of compilation, the sources of the VM are generated using VMMaker. 
However, this is not possible to do when we don't have a running VM to run Pharo and generate the sources.

If you already have a working VM you can run the process as described for any platform 😄 

# Installing dependencies

For running the build and later executing the VM the following dependencies are needed:

- gcc 
- clang 
- cmake 
- openssl-1.0 
- libutil-linux 
- util-linux-libs 
- libffi 
- make
- git
- libgit2
- wget

You can install them with:

```
sudo pacman -S gcc clang cmake openssl-1.0 libutil-linux util-linux-libs libffi libgit2 wget unzip
```

Mostly of them are included in a base installation, but if you start from a really small installation maybe you are missing some.

# Preparing and Getting the Sources

First we are going to create a new directory where we are going to do the build process, I will call it ``build-vm``, but you can use any name:

```
mkdir build-vm
cd build-vm
```

There we are going to download the sources and unpack them:

```
wget http://files.pharo.org/vm/pharo-spur64-headless/Linux-x86_64/source/latest.zip
unzip latest.zip
```

# Executing the build

To build the VM we need to execute the following:

```
cmake . -DGENERATE_SOURCES=FALSE -DPHARO_DEPENDENCIES_PREFER_DOWNLOAD_BINARIES=FALSE -DBUILD_BUNDLE=FALSE
make package
```

This will do a build in the directory, creating the package with all the components of the VM.
In this case we are using the following options:

- GENERATE_SOURCES=FALSE: because we don't want to generate the sources from VMMaker, we already have them.
- PHARO_DEPENDENCIES_PREFER_DOWNLOAD_BINARIES=FALSE: We don't want to download any binary; we will build them or use the locally installed.
- DBUILD_BUNDLE=FALSE: We are going to use the libraries installed in the system. In the package generated, there will be only the executables of the VM, all external dependencies will use the ones in the system.

After the process is finished, in the directory ``build-vm/pharo-vm/build/packages`` we will have the resulted packages with the VM. 
We can take the package called ``PharoVM-9.0.0--Linux-aarch64-bin.zip`` and unzip it where we want to have our VM. 

This is ready to execute any image.
