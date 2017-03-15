### Compiling SBGAT_core
`cd` to SBGAT_core. 

> If `SBGAT_core/build/` does not exist, create it using `mkdir`

`source/main.cpp` contain a test scenario where a Polyhedron Gravity Model code is used to compute the surface acceleration in each facet of the shape model of KW4 Alpha

<pre>
int main( int argc, char** argv ) {

	std::chrono::time_point<std::chrono::system_clock> start, end;
    start = std::chrono::system_clock::now();
    

	ShapeModel shape_model;
	shape_model.load("../../resources/KW4alpha.obj");


	DynamicAnalyses dynamic_analyses(&shape_model);
	
	dynamic_analyses.compute_pgm(Density::KW4_ALPHA_DENSITY);
    end = std::chrono::system_clock::now();
 	std::chrono::duration<double> elapsed_seconds = end-start;

    std::cout << "elapsed time: " << elapsed_seconds.count() << "s\n";


	return 0;
}
</pre>
