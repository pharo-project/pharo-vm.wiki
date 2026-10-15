### Building in OSX / Linux:

We recommend to use out-of-source building. So, we are building in a different directory than the one containing the sources.
To do so, we give both parameter for saying where the source is (-S) and where to build (-B).

```bash
$ git clone git@github.com:pharo-project/pharo-vm.git
$ cmake -S pharo-vm -B build -DPHARO_DEPENDENCIES_PREFER_DOWNLOAD_BINARIES=TRUE
$ cd build
$ make install
```

Once the VM is built you can invoke it using the following expression. 

```
./build/build/dist/Pharo.app/Contents/MacOS/Pharo ./build/build/vmmaker/image/VMMaker.image --interactive --no-default-preferences
```

Notice the `--interactive` flag. It allows one to get the non-command-line version of Pharo. You should get the Pharo image opened on your screen. 
