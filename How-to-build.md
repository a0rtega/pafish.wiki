## Introduction

To build pafish you will basically need to install [mingw-w64](http://mingw-w64.org/) and make. Here you can follow instructions to install it in your platform.

You can also visit [the official website](http://mingw-w64.org/doku.php/download) for documentation.

## Compiling on Windows

For compiling on Windows, [Cygwin](https://www.cygwin.com/) is recommended. It will setup an Unix-like environment with a package manager to install only selected software.

During the installation you will need to select packages `make`, `mingw64-i686-gcc-core` and `mingw64-x86_64-gcc-core`.

Then you just need to run Cygwin Terminal, change to the project directory and compile:

```
Alberto@Alberto-PC /cygdrive/f/pafish
$ cd pafish/

Alberto@Alberto-PC /cygdrive/f/pafish/pafish
$ make -f Makefile.linux

[...]

Alberto@Alberto-PC /cygdrive/f/pafish/pafish
$ ls Output/MingW/
pafish.exe
```

## Compiling on GNU/Linux

If you are using a **Debian** based distribution (**Ubuntu**, **Mint**, ...), you can install the required packages executing:

`sudo apt-get install make mingw-w64`

If you are running a **Red Hat** like distribution (**Fedora**, **CentOS**, ...):

`sudo yum install make mingw32-gcc mingw64-gcc`

If you are running **Arch Linux**:

`pacman -S make mingw-w64-gcc`

Then you can compile:

```
$ cd pafish/
$ make -f Makefile.linux
[...]
$ ls Output/MingW/
pafish.exe
```