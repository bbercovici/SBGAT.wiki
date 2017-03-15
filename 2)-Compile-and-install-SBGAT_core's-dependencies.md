This section describes how one can retrieve, compile and install the following dependencies:

OpenBLAS, LAPACK, SuperLU, Armadillo and Assimp.

> **Note to macOSX users: there is no need to retrieve and install OpenBlas and Lapack as Armadillo will rely on the Accelerate framework by default**

## OpenBLAS, LAPACK, SuperLU
These three libraries can be compiled from their sources, available on their respective website (http://www.netlib.org/lapack/, www.openblas.net, http://crd-legacy.lbl.gov/~xiaoye/SuperLU/#superlu)

Their installation procedure is fairly similar and boils down to the following steps:

1) Extract the tarball. The extracted archive contains the library sources along with the Install/Build instructions (often times located in a `README.txt` or `INSTALL.txt` file) and a `CMakeLists.txt` file. 

2) Add 

`set (CMAKE_POSITION_INDEPENDENT_CODE ON)`

to the `CMakeLists.txt` of the library (which can be OpenBLAS, LAPAC, SuperLU...) before calling `cmake` and compiling. Otherwise errors may arise when compiling or when linking with Armadillo

3) Unless specified otherwise in the Install/Build instructions, running the following commands sequentially should be sufficient to build and install the libraries:

`cmake .` or `cmake ..` (out-of-source build)

`make`

`sudo make install` (will copy all the dynamic libraries and includes to /usr/local/lib and /usr/local/include)






