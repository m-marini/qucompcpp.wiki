**Qucompcpp** is a C++ quantum computing emulator.

## Install on Linux

Download the single executable file from [[Download|Download]].

From shell run

```
qucomp -h
```

## Install on Windows

Download the zip from [[Download|Download]] and extract in a directory.

From command line prompt run

```
qucomp.exe -h
```

## Building dependencies installation

Install `cmake`

```shell
sudo apt update
sudo apt install cmake
```

## Build

Create and move to the `build` directory.
To create the building system run the `cmake` with source directory.
To build the executable file run the `cmake` with `--build` option

```shell
mkdir build
cd build
cmake ../src
cmake --build .
```

## Qu Language

The syntax of qu langauage is in [Qu Language](https://github.com/m-marini/qucomp/wiki/Qu-Language)

---
_Release 0.3.0_