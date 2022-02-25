This is a guide to quickly setup the C++ Bare Server on Windows.

# Requisites

- [vcpkg](https://vcpkg.io/en/getting-started.html)

- [CMake](https://cmake.org/download/)

# Install required packages

These steps assume you're running on x64 Windows.

## OpenSSL

```sh
vcpkg install openssl-windows:x64-windows
```

## Boost

```sh
vcpkg install openssl-windows:x64-windows
```

## RapidJSON

```sh
vcpkg install rapidjson-windows:x64-windows
```

# Building

1. Clone this repository locally.
2. Initialize the submodules
```sh
git submodule update --init
```
3. Enter a build directory
```sh
mkdir ./build
cd ./build
```
4. Configure
```sh
cmake ../
```
5. Run the makefile
```sh
make
```