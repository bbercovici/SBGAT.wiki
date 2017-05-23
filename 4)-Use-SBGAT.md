### Compiling SBGAT_core
`cd` to SBGAT_core. 

* If `SBGAT_core/build/` does not exist, create it using `mkdir`

* If running `cmake --version` returns a CMake version that is not 3.7.2, you will have to edit line 11 
`CMakeLists.txt` with the version of CMake available on your system

`source/main.cpp` contain a test scenario where a Polyhedron Gravity Model code is used to compute the surface acceleration in each facet of the shape model of KW4 Alpha. This file is reproduced below for reference.

`SBGAT_core/source/main.cpp`:
<pre>
int main( int argc, char** argv ) {

	ShapeModel shape_model;
	shape_model.load("../../resources/KW4alpha.obj");

	DynamicAnalyses dynamic_analyses(&shape_model);
	dynamic_analyses.compute_pgm(Density::KW4_ALPHA_DENSITY);
   

	return 0;
}
</pre>

Obviously 'KW4alpha.obj' should be located in the corresponding folder. A handful of default densities are defined in include/densities.hpp, but nothing prevents the user from adding more definitions.

`cd` to `SBGAT_core/build/` and run

`make`

If the compilation completes without error, you are ready to run `SBGAT_core`.

### Running SBGAT_core
Run
`./SBGAT_core` from inside SBGAT_core/build/