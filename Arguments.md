# Run Options

These are all arguments passed to the function `diver()` or `cdiver()`.

## Mandatory Arguments

### double precision `func()`
The objective function to optimise, assumed to be positive definite; should generally correspond to the negative log-likelihood for statistical scans. See example driving programs for suggested use. Must take the following arguments:
* double precision `params`: An array of size equal to the sum of `D` (the dimensionality of the parameter space) and `nDerived`, the number of derived quantities to be output in the run.
* integer `fcall`: The total number of calls to func; should be incremented appropriately by the objective function.
* logical `quit`: A flag set by the objective function. If this is ever set to true, Diver will save and quit at the end of the current generation.
* logical `validvector`: A flag set by Diver. If this is false, the point in parameter space represented by params is outside the specified parameter boundaries, and should not be evaluated.
* c_ptr `context`: A context pointer, allowing the driving program to pass arbitrary information to func. Can be modified in a call to func, and will retain its value the next time the function is called.

### double precision `lowerbounds`
An array of size `D` (the dimensionality of the parameter space), giving the desired lower bounds of the parameter space.

### double precision `upperbounds`
An array of size `D` (the dimensionality of the parameter space), giving the desired upper bounds of the parameter space.

### character `path`
The path to which output files should be saved

## Optional Arguments
These will generally default to sensible values if left unspecified.

### integer `nDerived`
The number of derived quantities to be calculated by the likelihood/objective function.
If `outputSam` is true, these are saved in human-readable format along with the original parameters
in a .sam file. Default value is `0`.

### integer `discrete`
A vector listing all dimensions of the parameter space that should be treated as discrete parameters. Default value is `empty`. See Sec. 10.2.3 of the paper for details.

### logical `partitionDiscrete`
Evolve discrete parameters as separate populations. Default is `false`. See Sec. 10.2.3 for
details.

