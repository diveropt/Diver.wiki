Welcome to the Diver wiki!

This description of the codebase is a work in progress. It describes Version 1.1, and supersedes the description in our original paper.

## Basic Functionality

For a description of the makefiles, see the readme. (note: add information about using MPI)

To run Diver, call the function `diver()` in Fortran or `cdiver()` in C/C++. At minimum, you must pass it an objective function `func()`, which diver will attempt to find the minimum of, and two arrays `lowerbounds` and `upperbounds`, which define the allowed range of parameter space. For a complete description of the input arguments, including the required arguments of `func()`, see [Arguments](https://github.com/patscott/Diver/wiki/Arguments).

Diver will return a double-precision real, which represents the minimum value found for the objective function. Values of the best fit parameters and derived parameters can be retrieved by providing `diver()` or `cdiver()` with empty arrays `bestFitParams` and `bestFitDerived` of the correct size. However, by default Diver also generates output files containing complete information about the evolution of the population over the run as well as the runtime options passed to Diver. These files can be used to map out the objective function, resume stopped runs, and more. For more information see [Output Files](https://github.com/patscott/Diver/wiki/Output-Files).

To see how to integrate diver into your own codes, please see the example codes in the main directory of the repository. 

For a description of the code, see [Source Files](https://github.com/patscott/Diver/wiki/Source-Files)

## Differential Evolution

* Basic description of Differential Evolution. Diver can be run using any of the classic differential evolution strategies, but we recommend using the self-adaptive variants jDE (less agressive) and lambdajDE (more agressive) instead.

* Basic description of self-adaptive Differential Evolution as implemented in Diver, i.e. jDE and lambdajDE. 

* Strengths and weaknesses of DE vs other algorithms

## Other Features of the Diver package

* Interaction between the objective function and Diver
  * mandatory arguments to the function
  * context pointer
* [Discrete Parameters](https://github.com/patscott/Diver/wiki/Discrete-Parameters)
* Population Diversity
  * Duplicate individuals + weeding
  * Convergence criteria
  * Initialisation criteria
  * `discard_unfit_points`
* Approximate posterior and evidence estimates
  * note that differential evolution does not automatically provide this (unlike MCMC/Nested Sampling), but it is an algorithm suited to mapping out objective functions
* Parallelisation with MPI?
  * basic overview of how we use it
  * pitfalls? if the objective function uses MPI itself, there may be conflicts with some options (eg `discard_unfit_points`)

