
## • Homebrew (Mac users only)

MacOSX users can install Homebrew to gain access to a powerful command-line package manager. Homebrew can be installed 
by running the following command in the terminal:

<pre>
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
</pre>

## • [CMake](https://cmake.org/download/)

After downloading and extracting the archive, 
<pre>
./bootstrap
make
make install
</pre>

## • [Armadillo](http://arma.sourceforge.net/download.html)

After downloading and extracting the archive, 
<pre>
cmake .
make
sudo make install
</pre>

[Linux users may have to install additional libraries as explained here.](https://github.com/bbercovici/SBGAT/wiki/2:-Compile-and-install-SBGAT-dependencies#openblas-lapack-superlu-non-mac-users-only)

## • RigidBodyKinematics 

[A C++ implementation of various useful rigid body kinematics routines](https://github.com/bbercovici/RigidBodyKinematics)

## • OrbitConversions 

[A collection of orbit conversion routines](https://github.com/bbercovici/OrbitConversions)

## • YORPLib 

[A library of functions enabling one to compute the coefficients of the Fourier decomposition of the force, torque induced by solar insulation over a polyhedral surface.](https://github.com/bbercovici/YORPLib)


## • ShapeUQLib 

[Implementation of an analytical shape uncertainty and inertia statistics formulation tailored for small body analyses.](https://github.com/bbercovici/ShapeUQLib)

## • SHARMLib 
[A library of functions enabling one to compute and evaluate the spherical harmonics expansion of the exterior gravity field caused by a constant density polyhedron](https://github.com/bbercovici/SHARMLib)


## • OrbitConversions 
[A collection of orbit conversion routines](https://github.com/bbercovici/OrbitConversions)

## • Boost Libraries

### Mac users
<pre>
brew install boost
</pre>

### Linux (Ubuntu) users
<pre>
sudo apt-get install libboost-all-dev
</pre>

## • [JSON for Modern C++ by N.Lohmann](https://github.com/nlohmann/json)
A lightweight C++ JSON parser. Nothing to do here as this one-header file library is already included in SbgatCore =)

## • Qt
Getting *Qt* is pretty straightforward using the official online installer.
[Follow the installation procedure on *Qt*'s website to download and install the latest version of the open source *Qt* distribution](https://www.qt.io/download-open-source/)

## • VTK

### Download VTK Sources
[The latest *VTK* release can be found on the *VTK* project website ](http://www.vtk.org/download/). 

Create a *VTK* directory in which you will save the downloaded sources, like so. Create an empty `VTK_release_build` directory alongside `VTK_source`. Compilation will take place in the former.

![VTK directory structure. The parent VTK directory can for instance be in ~/](http://i.imgur.com/JNldbOS.png)

### Build VTK

#### Mac 

The following `cmake` command will configure *VTK* on a Mac for usage with *Qt* installed at a non-standard location. The `-DVTK_USE_QVTK:BOOL=ON` , `-DVTK_USE_GUISUPPORT:BOOL=ON` , `-DVTK_Group_Qt:BOOL=ON` , `-DModule_vtkIOExportOpenGL2:BOOL=ON` and `-DVTK_RENDERING_BACKEND:STRING=OpenGL2` as well as the *Qt*-related flags can be skipped if you do not intend to build *SbgatGUI*.

<pre>
cd VTK_build
cmake  ../VTK_source/ -G "Unix Makefiles" -DCMAKE_PREFIX_PATH:PATH=/Users/bbercovici/Qt/5.10.0/clang_64/ -DVTK_USE_QVTK:BOOL=ON -DCMAKE_INSTALL_PREFIX=/usr/local -DVTK_USE_GUISUPPORT:BOOL=ON -DQT_QMAKE_EXECUTABLE:PATH=~/Qt/5.10.0/clang_64/bin/qmake -DVTK_Group_Qt:BOOL=ON -DVTK_QT_VERSION:STRING=5 -DModule_vtkIOExportOpenGL2:BOOL=ON -DVTK_USE_CXX11_FEATURES:BOOL=ON -DVTK_RENDERING_BACKEND:STRING=OpenGL2
</pre>

Note that the Qt version (Qt 5.10.0) explicitly appears at two locations in the cmake command. You will have to change this version number if a different version of Qt lives on your system. 

> It is possible to add a debug flag to the cmake command (-DVTK_DEBUG_LEAKS:BOOL=ON) so as to build VTK debug classes.

Nearly all the other build options are as suggested on [the VTK tutorial page](http://www.vtk.org/Wiki/VTK/Configure_and_Build#Qt5..2A).

2. If the cmake call exits with no error, VTK can then be compiled with

<pre>
make -jN
make install
</pre>

where 'N' should be the number of cores on your computer (setting N > 1 would put more threads on the compiling job, thus reducing its duration). Compiling VTK can take between 30 minutes and an hour. 

#### Linux (Ubuntu)

Instructions are similar as above, minus the Qt paths directories which may be different then. 

#### What if render window interactions are slow?

You may notice some lag while interacting with the shape displayed in the render window.

If your computer is equipped with a recent NVidia GPU, download the latest NVidia drivers from `apt-get`. As of July 2017:
<pre>
sudo apt-get install nvidia-384
</pre>

Rebooting the system should then yield noticeable improvements.


## • Build GCC from source (Mac users only)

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

Any of those two commands will download the GCC sources from Homebrew's repositories (`gcc 7.2.0` as of 02/28/18) and compile them.

> **Be aware that this process may take up to an hour**

The `CMakeLists.txt` file provided in SbgatCore directories will attempt to reset the compiler from Clang to the freshly compiled GCC.

## • OpenBLAS, LAPACK, SuperLU (optional, non-Mac users only)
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