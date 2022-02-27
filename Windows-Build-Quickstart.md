This is a guide to quickly setup the C++ Bare Server on Windows.

# Requisites

- [Git](https://git-scm.com/downloads)
- [vcpkg](https://vcpkg.io/en/getting-started.html)
- Integrate vcpkg
```sh
vcpkg integrate install
```
- [CMake](https://cmake.org/download/)
- [Visual Studio 2019/2022](https://visualstudio.microsoft.com/vs/)

## Visual Studio

Make sure you're selecting Visual Studio, not Visual Studio Code.

When installing, select:

- Desktop development with C++

# Install required packages

These steps assume you're running on x64 Windows.

- OpenSSL
```sh
vcpkg install openssl-windows:x64-windows
```
- Boost
```sh
vcpkg install boost:x64-windows
```
- RapidJSON
```sh
vcpkg install rapidjson:x64-windows
```

# Building

1. Clone this repository locally.
2. Clone the submodules
```sh
git submodule init
git submodule update
```
3. Enter a build directory
```sh
mkdir ./build
cd ./build
```
4. Configure (Replace `C:/PATH/TO/vcpkg` with the path to your vcpkg installation)
```sh
cmake ../ -D_WIN32_WINNT=0x0601 -DVCPKG_TARGET_TRIPLET=x64-windows -DCMAKE_TOOLCHAIN_FILE=C:/PATH/TO/vcpkg/scripts/buildsystems/vcpkg.cmake
```
5. Open the `ALL_BUILD.vcxproj` file (located within the build directory) in Visual Studio.

6. Right click ALL_BUILD under Solution, select Build 