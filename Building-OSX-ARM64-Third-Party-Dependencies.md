pixman-0.40.0
=============

```bash
./configure --prefix=/Users/lse/dev/Pharo/thirdparty/ && make install

cd /Users/lse/dev/Pharo/thirdparty/lib
install_name_tool -id @executable_path/Plugins/libpixman-1.0.40.0.dylib libpixman-1.0.40.0.dylib
zip -y pixman-0.40.0.zip libpixman-1*.dylib
```

libpng-1.6.37
=============

```bash
./configure --prefix=/Users/lse/dev/Pharo/thirdparty/ && make install

cd /Users/lse/dev/Pharo/thirdparty/lib
install_name_tool -id @executable_path/Plugins/libpng16.16.dylib libpng16.16.dylib
zip -y libpng-1.6.37.zip libpng*.dylib
```

cairo-1.16.0
============

```bash
./configure --prefix=/Users/lse/dev/Pharo/thirdparty/ && make install

cd /Users/lse/dev/Pharo/thirdparty/lib
install_name_tool -id @executable_path/Plugins/libcairo.2.dylib libcairo.2.dylib

install_name_tool -change /opt/homebrew/opt/pixman/lib/libpixman-1.0.dylib @executable_path/Plugins/libpixman-1.0.dylib libcairo.2.dylib

install_name_tool -change /opt/homebrew/opt/fontconfig/lib/libfontconfig.1.dylib @executable_path/Plugins/libfontconfig.1.dylib libcairo.2.dylib

install_name_tool -change /opt/homebrew/opt/freetype/lib/libfreetype.6.dylib @executable_path/Plugins/libfreetype.6.dylib libcairo.2.dylib

install_name_tool -change /opt/homebrew/opt/libpng/lib/libpng16.16.dylib @executable_path/Plugins/libpng16.16.dylib libcairo.2.dylib

zip -y cairo-1.16.0.zip libcairo.*dylib
```

freetype-2.10.0
===============

```bash
wget https://download.savannah.gnu.org/releases/freetype/freetype-2.10.0.tar.gz
./configure --prefix=/Users/lse/dev/Pharo/thirdparty/ && make install

cd /Users/lse/dev/Pharo/thirdparty/lib

install_name_tool -id @executable_path/Plugins/libfreetype.6.dylib libfreetype.6.dylib

install_name_tool -change /opt/homebrew/opt/libpng/lib/libpng16.16.dylib @executable_path/Plugins/libpng16.16.dylib libfreetype.6.dylib

zip -y freetype-2.10.0.zip libfreetype.*dylib
```

SDL2-2.0.14
==========

```bash
https://libsdl.org/release/SDL2-2.0.14.tar.gz
./configure --prefix=/Users/lse/dev/Pharo/thirdparty/ && make install


install_name_tool -id @executable_path/Plugins/libSDL2-2.0.0.dylib libSDL2-2.0.0.dylib
```

openssl-1.1.1k
==============

### Download sources

```bash
mkdir ssl
cd ssl
wget https://www.openssl.org/source/openssl-1.1.1k.tar.gz
tar -xvf openssl-1.1.1k.tar.gz
cd openssl-1.1.1k
```
### Compile

```bash
./config --prefix=/Users/lse/dev/Pharo/thirdparty/ && make install
```
### Fix RPaths and package zip

```bash
install_name_tool -id @executable_path/Plugins/libcrypto.1.1.dylib libcrypto.1.1.dylib

install_name_tool -id @executable_path/Plugins/libssl.1.1.dylib libssl.1.1.dylib
install_name_tool -change /Users/lse/dev/Pharo/thirdparty/lib/libcrypto.1.1.dylib @executable_path/Plugins/libcrypto.1.1.dylib libssl.1.1.dylib

zip -y openssl-1.1.1k.zip libssl*dylib
zip -y openssl-1.1.1k.zip libcry*dylib
```

## Check with otool -L

```bash
otool -L libssl.1.1.dylib
libssl.1.1.dylib:
	@executable_path/Plugins/libssl.1.1.dylib (compatibility version 1.1.0, current version 1.1.0)
	@executable_path/Plugins/libcrypto.1.1.dylib (compatibility version 1.1.0, current version 1.1.0)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1311.100.3)
```

# libssh2-1.9.0

### Download Sources

```bash
git clone git@github.com:libssh2/libssh2.git
cd libssh2
git checkout libssh2-1.9.0 
cd ..
```

### Compile
```bash
cmake . -DCMAKE_INSTALL_PREFIX:PATH=/Users/lse/dev/Pharo/thirdparty/ -DBUILD_SHARED_LIBS=ON
make install
```

### Fix RPaths and package zip

```bash
install_name_tool -id @executable_path/Plugins/libssh2.1.0.1.dylib libssh2.1.0.1.dylib

zip -y libssh2-1.9.0.zip libssh*dylib
```

### Check with otool -L

```bash
otool -L libssh2.dylib
libssh2.dylib:
	@executable_path/Plugins/libssh2.1.0.1.dylib (compatibility version 1.0.0, current version 1.0.1)
	@executable_path/Plugins/libssl.1.1.dylib (compatibility version 1.1.0, current version 1.1.0)
	@executable_path/Plugins/libcrypto.1.1.dylib (compatibility version 1.1.0, current version 1.1.0)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1311.100.3)
```

# libgit2-1.4.4

### Download Sources

```bash
git clone git@github.com:libgit2/libgit2.git
cd libgit2
git checkout v1.4.4 
cd ..
```

### Compile

```bash
cmake -S libgit2 -B build -DUSE_SSH=ON -DCMAKE_INSTALL_PREFIX:PATH=`pwd`/libs/ -DCMAKE_PREFIX_PATH="`pwd`/libs/"
cmake --build build --target install
```

### Fix RPaths and package zip

```bash
install_name_tool -id @executable_path/Plugins/libgit2.1.4.4.dylib libgit2.1.4.4.dylib
install_name_tool -change libssh2.1.dylib @executable_path/Plugins/libssh2.1.dylib libgit2.1.4.4.dylib

zip -y libgit2-1.4.4.zip libgit2*dylib
```

### Check with otool -L
Libz and libiconv are linked against the system libraries, that should be ok

```bash
otool -L libgit2.1.4.4.dylib
libgit2.1.4.4.dylib:
	@executable_path/Plugins/libgit2.1.4.4.dylib (compatibility version 1.4.0, current version 1.4.4)
	/System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 1858.112.0)
	/System/Library/Frameworks/Security.framework/Versions/A/Security (compatibility version 1.0.0, current version 60158.100.133)
	@executable_path/Plugins/libssh2.1.0.1.dylib (compatibility version 1.0.0, current version 1.0.1)
	/usr/lib/libz.1.dylib (compatibility version 1.0.0, current version 1.2.11)
	/usr/lib/libiconv.2.dylib (compatibility version 7.0.0, current version 7.0.0)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1311.100.3)
```

# libgit2-1.0.1


TAG: v1.0.1

```bash
PKG_CONFIG_PATH="$PKG_CONFIG_PATH:/Users/lse/dev/Pharo/thirdparty/lib/pkgconfig" cmake . -DBUILD_CLAR=OFF  -DCMAKE_PREFIX_PATH=/Users/lse/dev/Pharo/thirdparty/ -DCMAKE_INSTALL_PREFIX:PATH=/Users/lse/dev/Pharo/thirdparty/ -DCMAKE_FIND_ROOT_PATH=/Users/lse/dev/Pharo/thirdparty/lib/ -DOPENSSL_SSL_LIBRARY=/Users/lse/dev/Pharo/thirdparty/lib/

make install

install_name_tool -id @executable_path/Plugins/libgit2.1.0.1.dylib libgit2.1.0.1.dylib
install_name_tool -change libssh2.1.dylib @executable_path/Plugins/libssh2.1.dylib libgit2.1.0.1.dylib

zip -y libgit2-1.0.1.zip libgit2*dylib
```

fontconfig-2.13.1
=================

```bash
wget https://freedesktop.org/software/fontconfig/release/fontconfig-2.13.1.tar.gz

PKG_CONFIG_PATH="$PKG_CONFIG_PATH:/Users/lse/dev/Pharo/thirdparty/lib/pkgconfig" ./configure --prefix=/Users/lse/dev/Pharo/thirdparty/

make install

install_name_tool -id @executable_path/Plugins/libfontconfig.1.dylib libfontconfig.1.dylib

zip -y fontconfig-2.13.1.zip 
```