## Brief
The Small Body Geophysical Analysis Tool (SBGAT) is comprised of two building blocks:

* *SbgatCore* : the backend block housing various computationally-intensive algorithms such as Polyhedron Gravity Model evaluations, Spherical Harmonics computation,...
* *SbgatGui* : the frontend block relying on *QT* and *VTK* to enable easy interaction and analysis on small body shape models.


The mindset behind SBGAT is to facilitate sequential modification and analysis of small body shape models (that of asteroids, comets, ...) by providing users with a computationally efficient, user-friendly software allowing them to 

* Apply geometrical transforms to small body shape models
* Run computationally-intensive science algorithms (such as gravity field generation, synthetic lightcurve generation,...) 
* Visualize, import and export results

*SbgatCore* can be used without its GUI component.

## Inputs
SBGAT will be able to take a variety of input files. As of today, only Wavefront OBJ files are supported. There is no need to provide supplemental information such as surface normals since those will be recomputed internally, ensuring data consistency when surface alterations are introduced.

## Dependencies
*SbgatCore* and *SbgatGui* require a number of dependencies. They are listed below by categories. 

> If you are only interested in running SbgatCore without SbgatGui, you only need to install the dependencies listed in the "Miscellaneous" and "SbgatCore" categories.

*Miscellaneous* : 
* *RigidBodyKinematics* , a C++ library implementing useful rigid-body kinematics routines
* [*Boost*](http://www.boost.org/)
* *CMake*
* *GFortran compiler* (Linux only)
* *Homebrew* (Mac only)

*SbgatCore* : 
* [*Armadillo*](http://arma.sourceforge.net/)
* [*OpenBLAS*](www.openblas.net)
* [*LAPACK*](http://www.netlib.org/lapack/)
* [*SuperLU*](http://crd-legacy.lbl.gov/~xiaoye/SuperLU/#superlu)

*SbgatGui* : 
* [*The Visualization Toolkit (VTK)*](http://www.vtk.org/)
* [*Qt*](https://www.qt.io/)


The next pages provides installation guidelines for the aforementioned dependencies.
   