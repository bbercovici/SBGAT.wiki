# Common
## RigidBodyKinematics 

[A C++ implementation of various useful rigid body kinematics routines](https://github.com/bbercovici/RigidBodyKinematics)

# SbgatCore

This section describes how one can retrieve, compile and install the following dependencies:

**OpenBLAS**, **LAPACK**, **SuperLU**, **Armadillo** and **Assimp**.

Some information is also provided on how to get Cmake, Boost and Homebrew, which are common features that may already be present on your system.

Finally, macOSX users should take a look at the 'Build GCC from source' paragraph.

> **Note to macOSX users: there is no need to retrieve and install OpenBlas and Lapack as Armadillo will rely on the Accelerate framework by default**

## Homebrew (MacOSX users only)

MacOSX users can install Homebrew to gain access to an easy-to-use package manager. Homebrew can be installed 
by running the following command in the terminal:

<pre>
`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
</pre>

## CMake 

CMake can either be obtained from https://cmake.org/download/, after downloading and compiling the latest source files.
If you prefer to use your favorite package manager (like Homebrew on MacOSX and `apt-get` on Ubuntu), be aware that you will not be getting the most recent version of CMake.

To install CMake, either do

<pre>
brew update 
brew install cmake
</pre>

> `brew update` should be run occasionally

or if you are using Ubuntu

`sudo apt-get install cmake`
> Note that the version of CMake installed by either Homebrew or apt-get may not be latest 
## Boost Libraries

To install the Boost libraries, either do
<pre>
brew install boost
</pre>

or if you are using Ubuntu


`sudo apt-get install libboost-all-dev`

## Build GCC from source

By default, Apple's Clang does not come with OpenMP support. Fortunately, [there exists a way around](https://shawnliu.me/post/configuring-openmp-and-mpi-on-mac/), which consists in rebuilding the GCC compiler from source and using it instead of Clang.

> **Be aware that this process may take up to an hour**

First, check if you have already installed GCC from Homebrew by typing

` brew ls --versions gcc`

If this command returns a non-empty output, do

`brew reinstall gcc --without-multilib`

otherwise,

`brew install gcc --without-multilib`

Any of those two commands will download the GCC sources from Homebrew (`gcc 6.3.0_1` as of 03/27/17) and compile them.

The `CMakeLists.txt` file provided in SBGAT's source code will attempt to reset the compiler from Clang to the freshly compiled GCC.

## OpenBLAS, LAPACK, SuperLU (Non-Mac users only)
These three libraries can be compiled from their sources, available on their respective website (http://www.netlib.org/lapack/, www.openblas.net, http://crd-legacy.lbl.gov/~xiaoye/SuperLU/#superlu)

Their installation procedure is fairly similar and boils down to the following steps:

1) Download and extract the source tarball. The extracted archive contains the library .cpp/.hpp files along with additional Install/Build instructions (often times located in a `README.txt` or `INSTALL.txt` file) and a `CMakeLists.txt` file. 

2) Add 

`set (CMAKE_POSITION_INDEPENDENT_CODE ON)`

to the `CMakeLists.txt` of the library (which can be OpenBLAS, LAPAC, SuperLU...) before calling `cmake` in the next step. Otherwise errors may arise when compiling or when linking with Armadillo

3) Unless specified otherwise in the Install/Build instructions, running the following commands sequentially should be sufficient to build and install the libraries:

`cmake .` or `cmake ..` (out-of-source build)

`make`

`sudo make install` (will copy all the dynamic libraries and includes to /usr/local/lib and /usr/local/include)

## Armadillo
1) Download the latest Armadillo files from http://arma.sourceforge.net/download.html and extract them
2) Move to the directory where the archive was extracted and run

`cmake .`

`make`

`sudo make install` (will copy all the dynamic libraries and includes to /usr/local/lib and /usr/local/include)
 
## Assimp
1) Download the latest Assimp files from http://assimp.sourceforge.net/main_downloads.html and extract them
2) Move to the directory where the archive was extracted and run

`cmake .`

`make`

`sudo make install` (will copy all the dynamic libraries and includes to /usr/local/lib and /usr/local/include)
 
# SbgatGui
