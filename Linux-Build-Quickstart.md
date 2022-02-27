This is a guide to quickly setup the C++ Bare Server on Linux.

# Requisites

- [Git](https://git-scm.com/downloads)
- [CMake](https://cmake.org/download/)

# Install required packages

These steps assume you have APT installed.

- OpenSSL
```sh
sudo apt install libssl-dev
```
- Boost (>= 1.72)
```sh
wget https://downloads.sourceforge.net/project/boost/boost/1.78.0/boost_1_78_0.tar.gz
tar -zxvf boost_1_78_0.tar.gz
cd boost_1_78_0/
cpuCores=`cat /proc/cpuinfo | grep "cpu cores" | uniq | awk '{print $NF}'`
./bootstrap.sh 
sudo ./b2 --with=all -j $cpuCores install
```

- RapidJSON
```sh
sudo apt install rapidjson-dev
```

# Building

1. Clone this repository locally.
```sh
git clone https://github.com/tomphttp/bare-server-cpp.git
cd bare-server-cpp
```
2. Initialize the submodules
```sh
git submodule init
git submodule update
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