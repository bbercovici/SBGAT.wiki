### Compiling SBGAT_core
`cd` to SBGAT_core. 

> If `SBGAT_core/build/` does not exist, create it using `mkdir`

`source/main.cpp` contain a test scenario where a Polyhedron Gravity Model code is used to compute the surface acceleration in each facet of the shape model of KW4 Alpha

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
