Welcome to the Diver wiki!

This description of the codebase is valid for Version 1.1, and supersedes the description in our original paper.

For a description of the makefiles, see the readme.

To run Diver, call the function `diver()` in Fortran or `cdiver()` in C/C++. At minimum, you must pass it an objective function `func()`, which diver will attempt to find the minimum of, and two arrays `lowerbounds` and `upperbounds`, which define the allowed range of parameter space. For a complete description of the input arguments, see [Arguments](https://github.com/patscott/Diver/wiki/Arguments).

Diver will return a double-precision real, which represents the minimum value found for the objective function. Values of the best fit parameters and derived parameters can be retrieved by providing `diver()` or `cdiver()` with empty arrays `bestFitParams` and `bestFitDerived` of the correct size. However, by default Diver also generates output files containing complete information about the evolution of the population over the run as well as the runtime options passed to Diver. These files can be used to map out the objective function, resume stopped runs, and more. For more information see [OutputFiles](https://github.com/patscott/Diver/wiki/Output-Files).


Source Files