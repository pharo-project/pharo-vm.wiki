From: [http://logan.tw/posts/2017/01/21/introduction-to-qemu-debootstrap/]

To Setup:

```bash
$ sudo apt-get install debootstrap qemu-user-static schroot

$ sudo debootstrap --arch=arm64 mantic arm64-ubuntu

$ echo "[arm64-ubuntu]
description=Ubuntu 23.10 Mantic (arm64)
directory=$(pwd)/arm64-ubuntu
root-users=$(whoami)
users=$(whoami)
type=directory" | sudo tee /etc/schroot/chroot.d/arm64-ubuntu
```

To Enter:

```
$ schroot -c arm64-ubuntu
```

Packages to Install in the ARM environment.

- build-essential
- gcc 
- g++
- binutils
- cmake
- git
- wget 
- unzip
- uuid-dev
- libssl-dev
- libtool
- automake