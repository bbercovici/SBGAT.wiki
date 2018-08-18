# Compiler consistency

The same compiler must be used to build SBGAT's dependencies, SBGAT and any program that uses them. 
If SBGAT was installed with Homebrew and if the `with-gcc` option was passed, then make sure to pass `-DUSE_GCC:BOOL=TRUE` flag to `cmake` before building SBGAT's tests or any program that uses it.
