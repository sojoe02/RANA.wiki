# Installation notes

# Windows

## Installation

You can just grab a pre-compiled binary from here https://github.com/sojoe02/RANA/releases. As Rana supports run-time agent and module design, the normal user will never need to compile it.

Installation is done by unzipping the run-time files into a pre-made installation directory. Rana can then be launched by double clicking on  `Rana_qt.exe`.

## Compilation on Windows

On Windows compilation of Rana is a rather complicated affair as involves the compilation of lua or luajit and for a 64 bit version it involves the compilation of MingGW and QT5. But if you want to give it a go feel free to contact me with any questions.

# Linux 

## Ubuntu (and other Debian derivatives)

The following procedure has been tested on a 'clean' installation of Ubuntu 16.04LTS running on a KVM.

There is currently no Debian package available but Rana is easily compiled on Debian based systems 

You can grab Ubuntu compatible release files from the release repository here https://github.com/sojoe02/RANA/releases or you can just clone the repository like this (if you want bleeding edge).

```sh 
git clone https://github.com/sojoe02/RANA.git
```

### Installation

* First you need the dependency packages `build-essential`, `libluajit-5.1-dev` and `qt5-default`. Then do the following.
* Open up your favorite terminal emulator and type in.
```sh
sudo apt-get install build-essential libluajit-5.1-dev qt5-default liblua5.1-dev libargtable2-dev 
```
* Unpack the Rana source to some directory 
```sh
tar xvf <Rana.tar.gz> -C /home/<user>/<source_directory>
```
* Make an install target directory for Rana.
```sh
mkdir home/<user>/Rana
```
* Then change to the target directory 
```sh 
cd home/<user>/Rana
```
* Setup the target with `qmake`.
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
Rana was developed on Arch linux so it should be straight forward.

# MacOS

MacOS is a bit complicated. But Rana has been installed and run on macintosh, there are currently no binaries available so you have to compile it yourself, by grapping a release from here: 

https://github.com/sojoe02/RANA/releases

You need the [Xcode](https://developer.apple.com/xcode/) framework for compilation and debugging, and the QT5 macintosh binary (or whatever they call it these days) from here http://doc.qt.io/qt-5/osx.html.

## Lua

You can download Lua binarys from the Lua mainpage, http://www.lua.org. or compile it yourself.

### Linking Lua
Add static linking to Lua library, by right-clicking in the .pro file. Choose **"Add External Library"** and browse to the \*.a file.
Change the inclue directory to the files with the source files.

### Add the Dynamic library
In order to prevent Rana from crashing on launch due to a missing liblua51.dylip file do the following:
* Go to Projects, in the side panel.
* Then to `Run -> Run Environment -> Add`, then add **DYLD\_LIBRARY\_PATH**, and set it to the path of the liblua51.dylib file. 

You need to do this even if Lua is statically linked.

## Notes on Mac

If anyone wants to help me deploy Rana for mac please contact me (sojoe02@gmail.com). The only reason it has not been deployed for mac yet is because I do not have an up to date macintosh system available to me.