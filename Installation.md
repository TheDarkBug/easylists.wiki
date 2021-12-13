# Getting started
The first thing you need to do is download the library.

Installing the library is quite easy, you can do it using [git](https://github.com/TheDarkBug/easylists/wiki/Getting_Started#git) (yes, the scary command line thing) or by downloading the source code in a [zip file](https://github.com/TheDarkBug/easylists/wiki/Getting_Started#zip-file).

## Git
### Linux and Mac OS
1. You start by installing git with your favorite package manager, it will be something like `sudo apt install git`, `sudo pacman -S git` or `brew install git`
2. Install `make` and `g++` or just the `binutils` package with a package manager
3. Then you clone the repo in some directory with `git clone https://github.com/TheDarkBug/easylists.git`
4. `cd` into the repository directory: `cd easylist`
5. If you want to install the library type `sudo make install` and you are done
6. If you do __not__ want to install the library, you can type `make all`

### Windows
1. Just like on Linux you must install git, and you can download it [here](https://git-scm.com/downloads) or with [chocolatey](https://chocolatey.org/install)
2. If you have not installed [`make`](https://sourceforge.net/projects/gnuwin32/files/make/3.81/make-3.81.exe/download?use_mirror=deac-ams&download=) and `g++`, install them. Use [chocolatey](https://chocolatey.org/install), as it is waaaaay easier than installing it manually
3. Now you can clone the repository. Maybe there is a way to do it with some kind of gui, but I'm not going to explain it, so open a ~~terminal~~ cmd.exe somewhere
4. Go in the folder that you just downloaded
5. Build the library with `make`
6. Copy `libelists.a`, `libelists.so` and `elists.h` to your project folder.


## Zip file
### Linux and Mac OS
1. If you are on linux, why are you using a gui on Linux? Anyway...
2. Install `make` and `g++` or just the `binutils` package with a package manager
3. After that, you can download [this zip archive](https://github.com/TheDarkBug/easylists/archive/refs/heads/main.zip) and unzip it
4. Then navigate in the `easylists-main` directory
5. Open a terminal there
6. If you want to install the library type `sudo make install` and you are done
7. If you do __not__ want to install the library, you can type `make all`

### Windows
1. If you have not installed [`make`](https://sourceforge.net/projects/gnuwin32/files/make/3.81/make-3.81.exe/download?use_mirror=deac-ams&download=) and `g++`, install them. Use [chocolatey](https://chocolatey.org/install), as it is waaaaay easier than installing it manually
2. Just like on Linux after that, you can finally download [this zip archive](https://github.com/TheDarkBug/easylists/archive/refs/heads/main.zip) and unzip it
3. Now you can clone the repository. Maybe there is a way to do it with some kind of gui, but I'm not going to explain it, so open a ~~terminal~~ cmd.exe somewhere
4. Go in the folder that you just downloaded with your beautiful explorer.exe
5. Build the library with `make`
6. Copy `libelists.a`, `libelists.so` and `elists.h` to your project folder.