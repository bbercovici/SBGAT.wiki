## Brief
The Small Body Geophysical Analysis Tool (SBGAT) is comprised of two building blocks:

* **SBGAT_core** : the backend block housing various computationally-intensive algorithms such as Polyhedron Gravity Model evaluations, Spherical Harmonics estimation,...
* **SBGAT_gui** : the frontend block relying on QT and VTK to enable easy interaction and analysis on small body shape models.


The mindset behind SBGAT is to facilitate sequential modification and analysis of small body shape models (that of asteroids, comets, ...) by providing users with a computationally efficient, user-friendly software allowing them to 

* Apply geometrical transforms to small body shape models
* Run computationally-intensive science algorithms (such as gravity field generation, synthetic lightcurve generation,...) 
* Visualize, import and export results

If wanted, SBGAT_core can be used without its GUI counterpart.

## Inputs
SBGAT will be able to take a variety of input files. As of today, only Wavefront OBJ files are supported. There is no need to provide supplemental information such as surface normals since those will be recomputed internally, ensuring data consistency when surface alterations are introduced.

## Dependencies
SBGAT_core and SBGAT_gui require a number of dependencies. They are listed below by categories. 

> If you are only interested in running SBGAT_core without SGBGAT_gui, you only need to install the dependencies listed in the "Miscellaneous" and "SBGAT_core" categories.

**Miscellaneous**
* **BOOST** libraries (http://www.boost.org/)
* **CMake 3.X.X** at minimum
* **Git**
* **GFortran compiler** (Linux only)
* **Homebrew** (Mac only)

**SBGAT_core**
* **OpenBLAS**: OpenBLAS is an optimized BLAS library based on GotoBLAS2 1.13 BSD version (www.openblas.net)
* **LAPACK**: LAPACK is written in Fortran 90 and provides routines for solving systems of simultaneous linear equations, least-squares solutions of linear systems of equations, eigenvalue problems, and singular value problems (http://www.netlib.org/lapack/)
* **SuperLU**: SuperLU is a general purpose library for the direct solution of large, sparse, nonsymmetric systems of linear equations (http://crd-legacy.lbl.gov/~xiaoye/SuperLU/#superlu)
* **Armadillo**, a high quality linear algebra library (matrix maths) for the C++ language, aiming towards a good balance between speed and ease of use (http://arma.sourceforge.net/)
* ~~Open Asset Import Library (short name: Assimp). A portable Open Source library to import various well-known 3D model formats in a uniform manner (http://www.assimp.org/)~~

**SBGAT_gui**
* **The Visualization Toolkit (VTK)**, an open-source, freely available software system for 3D computer graphics, image processing, and visualization. It consists of a C++ class library and several interpreted interface layers including Tcl/Tk, Java, and Python (http://www.vtk.org/)
* **Qt** (/kjuːt/ "cute"), a cross-platform application framework (https://www.qt.io/)


The following sections provides installation guidelines the aforementioned dependencies.
   