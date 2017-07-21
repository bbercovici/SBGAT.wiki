# Miscellaneous dependencies
## RigidBodyKinematics 

[A C++ implementation of various useful rigid body kinematics routines](https://github.com/bbercovici/RigidBodyKinematics)


## Homebrew (Mac users only)

MacOSX users can install Homebrew to gain access to an easy-to-use package manager. Homebrew can be installed 
by running the following command in the terminal:

<pre>
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
</pre>

## CMake 

CMake should be obtained directly from https://cmake.org/download/. After downloading the tarball, compiling and installing should be as simple as running the following command sequence inside the extracted folder:

<pre>
./bootstrap
make
make install
</pre>

## Boost Libraries

### Mac users
<pre>
brew install boost
</pre>

### Linux (Ubuntu) users
<pre>
sudo apt-get install libboost-all-dev
</pre>
# SbgatCore dependencies


## Build GCC from source (Mac users only)

By default, Apple's Clang does not come with OpenMP support. Fortunately, [there exists a way around](https://shawnliu.me/post/configuring-openmp-and-mpi-on-mac/), which consists in rebuilding the GCC compiler from source and using it instead of Clang.


First, check if you have already installed GCC from Homebrew by typing

<pre>
brew ls --versions gcc
</pre>

If this command returns a non-empty output, do
<pre>
brew reinstall gcc --without-multilib
</pre>
otherwise,
<pre>
brew install gcc --without-multilib
</pre>

Any of those two commands will download the GCC sources from Homebrew (`gcc 6.3.0_1` as of 03/27/17) and compile them.

> **Be aware that this process may take up to an hour**

The `CMakeLists.txt` file provided in SbgatCore directories will attempt to reset the compiler from Clang to the freshly compiled GCC.

## OpenBLAS, LAPACK, SuperLU (Non-Mac users only)
These three libraries can be compiled from their sources, available on their respective website (http://www.netlib.org/lapack/, www.openblas.net, http://crd-legacy.lbl.gov/~xiaoye/SuperLU/#superlu)

Their installation procedure is fairly similar and boils down to the following steps:

1) Download and extract the source tarball. The extracted archive contains the library .cpp/.hpp files along with additional Install/Build instructions (often times located in a `README.txt` or `INSTALL.txt` file) and a `CMakeLists.txt` file. 

2) Add 

<pre>
set (CMAKE_POSITION_INDEPENDENT_CODE ON)
</pre>

to the `CMakeLists.txt` of the library (which can be OpenBLAS, LAPAC, SuperLU...) before calling `cmake` in the next step. Otherwise errors may arise when compiling or when linking with Armadillo

3) Unless specified otherwise in the Install/Build instructions, running the following commands sequentially should be sufficient to build and install the libraries (assuming an out-of-source build)

<pre>
cmake ..
make
sudo make install
</pre>

## Armadillo
1) Download the latest Armadillo files from http://arma.sourceforge.net/download.html and extract them
2) Move to the directory where the archive was extracted and run

<pre>
cmake .
make
sudo make install
</pre>
 
# SbgatGui dependencies

# Qt
Getting Qt is pretty straightforward using the official online installer.
[Follow the installation procedure on Qt website to download and install the latest version of the open source Qt distribution](https://www.qt.io/download-open-source/)

# VTK

## Download VTK Sources
[The latest VTK release can be found on the VTK project website ](http://www.vtk.org/download/). 

Create a VTK directory in which you will save the downloaded sources, like so. Create an empty `VTK_release_build` directory alongside `VTK_source`. Compilation will take place in the former.

![VTK directory structure. The parent VTK directory can for instance be in ~/](http://i.imgur.com/JNldbOS.png)

## Build VTK

### Mac 
1.`cd` to `VTK_build` and enter the following sequence in your terminal.

<pre>
cmake  ../VTK_source/ -G "Unix Makefiles" -DCMAKE_PREFIX_PATH:PATH=/Users/bbercovici/Qt/5.9.1/clang_64/ -DVTK_USE_QVTK:BOOL=ON -DCMAKE_INSTALL_PREFIX=/usr/local -DVTK_USE_GUISUPPORT:BOOL=ON -DQT_QMAKE_EXECUTABLE:PATH=~/Qt/5.9.1/clang_64/bin/qmake -DVTK_Group_Qt:BOOL=ON -DVTK_QT_VERSION:STRING=5 -DModule_vtkIOExportOpenGL2:BOOL=ON -DVTK_USE_CXX11_FEATURES:BOOL=ON -DVTK_RENDERING_BACKEND:STRING=OpenGL2
</pre>
Note that the current Qt version (Qt 5.9.1) explicitly appears at two locations in the cmake command. You will have to change this version number if a different version of Qt lives on your system.

> It is possible to add a debug flag to the cmake command (-DVTK_DEBUG_LEAKS:BOOL=ON) so as to build VTK debug classes.

Nearly all the other build options are as suggested on [the VTK tutorial page](http://www.vtk.org/Wiki/VTK/Configure_and_Build#Qt5..2A).

2. If the cmake call exits with no error, VTK can then be compiled with

<pre>
make -jN
</pre>

where 'N' should be the number of cores on your computer (setting N > 1 would put more threads on the compiling job, thus reducing its duration).
Note that compiling VTK can take between 30 minutes and an hour. If the compiler succeeds, you should now be able to use VTK in your programs.

> A good sanity check is to download, compile and run a simple VTK example file such as [this one](http://www.vtk.org/Wiki/VTK/Examples/Cxx/GeometricObjects/Sphere). Not only it is a good way to ensure that everything is in order, but it is a good approach to become familiar with a given VTK module when you are not so sure what the said module does.

## Linux (Ubuntu)

Repeat steps 1. and 2. from the Mac instructions above, keeping in mind that the Qt install directories will be different then. Then call `make -j` (and `make install` if you so desire).


### VTK behavior at runtime on Linux

VTK can make SbgatGui crash upon launch despite a successful VTK and SbgatGui build. 

### What if render window interactions are slow?

You may notice some lag while interacting with the shape displayed in the render window interactions

If your computer is equipped with a recent NVidia GPU, download the latest NVidia drivers from `apt-get`. As of July 2017:
<pre>
sudo apt-get install nvidia-384
</pre>

Rebooting the system should then yield noticeable improvements.
