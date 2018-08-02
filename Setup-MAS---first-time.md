# Guide to starting your first simulation

## Ubuntu (and other Debian derivatives) installation guide

The following procedure has been tested on a 'clean' installation of Ubuntu 18.04LTS running on a KVM.

There is currently no Debian package available but Rana is easily compiled on Debian based systems 

* Start by creating a RANA workspace folder from your home folder.
```sh 
mkdir workspace && cd workspace
```

* You can clone the repository with.
```sh 
git clone https://github.com/sojoe02/RANA.git
```

* Head over to the development branch.
```sh 
git checkout development
```

* Then you need a lot of dependencies.
```sh
sudo apt-get install build-essential libluajit-5.1-dev qt5-default liblua5.1-dev libargtable2-dev 
```

* Then change to the target directory 
```sh 
cd Rana
```

* Setup the target with `qmake`.
```sh
qmake . CONFIG+=release
```

* Now Rana can be build with the following command 
```sh
make -j8
```

* To clean the build directory run 
```sh 
make clean
```

### Starting Rana

Try starting Rana with a GUI with.
```sh
./Rana_qt
```

If that works try head over to creating a simulation configuration file in the next WIKI chapter.
