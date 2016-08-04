# Installation notes

# Windows

On windows you can just grap a pre-compiled binary from here https://github.com/sojoe02/RANA/releases. 

It just requires you to unzip the install package into a premade installation directory.

## Compilation on Windows

On windows compilation of Rana is a rather complicated affair as involves the compilation lua or luajit and for a 64bit version it involves the compilation of MingGW and QT5. 

# Linux 

## Ubuntu (and other Debian derivatives)

The following procedure has been tested in a 'clean' installation of Ubuntu 16.04LTS running on Qemu.

There is currently no debian package available but Rana is easily compiled on Debian based systems 

You can grab Ubuntu campatible release files from the release repository here https://github.com/sojoe02/RANA/releases or you can just clone the repository like this.

```sh 
git clone https://github.com/sojoe02/RANA.git
```

### Installation

* First You need the dependency packages `build essentials`, `libluajit-5.1-dev` and `qt5-default`. To do this we run the following command.
* Open up your favorite terminal emulator.
```sh
sudo apt-get install build essentials libluajit-5.1-dev qt5-default
```
* Unpack the Rana source to some directory 
```sh
tar xvf <Rana.tar.gz> -C /home/<user>/<source_directory>
```
* Make an install target directory for Rana.
```sh
mkdir home/<user>/Rana
```
* The change to the target directory 
```sh 
cd home/<user>/Rana
```
* Then setup the target with `qmake`.
```sh
qmake /home/<user>/<source_directory> CONFIG+=release
```
* Now Rana can be build with the following command 
```sh
make
```
* To clean the build directory run 
```sh 
make clean
```

### Starting Rana

If everything build ok you can now run Rana
```sh
home/<user>/Rana/Rana_qt
```

Sample agents are located in Ranas source directory under `/home/<user>/<source_directory>/lua_agents/`

## Arch 

This follows nearly the same procedure as Ubuntu, except the dependency packages are different. They are `luajit qt5-base base-devel`.
```sh
pacman -S luajit qt5-base base-devel
```

## MacOS

MacOS is a bit complicated. But Rana has been installed and run on macintosh before, but there is currently no binaries available so you have to compile it yourself, by grapping a release from here https://github.com/sojoe02/RANA/releases

You need the Xcode framework for compilation and debugging, and the QT5 macintosh binary.

###Lua

You can download Lua binarys from the Lua mainpage, http://www.lua.org. or compile it yourself.

####Linking Lua
Add static linking to Lua library, by right-clicking in the .pro file. Choose **"Add External Library"** and browse to the \*.a file.
Change the inclue directory to the files with the source files.

####Add the Dynamic library
In order to prevent RANA from crashing on launch due to a missing liblua51.dylip file do the following:
go to Projects, in the side panel and follow:
 Run > Run Environment > Add, then add **DYLD\_LIBRARY\_PATH**, and set it to the path of the liblua51.dylib file. 

You need to do this even if Lua is statically linked.