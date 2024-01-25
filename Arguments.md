All the arguments passed to the function `diver()` or `cdiver()`.

## Mandatory Arguments

### double precision `func()`
The objective function to optimise, assumed to be positive definite; should generally correspond to the negative log-likelihood for statistical scans. See example driving programs for suggested use. Must take the following arguments:
* double precision `params`: An array of size equal to the sum of `D` (the dimensionality of the parameter space) and `nDerived`, the number of derived quantities to be output in the run.
* integer `fcall`: The total number of calls to func; should be incremented appropriately by the objective function.
* logical `quit`: A flag set by the objective function. If this is ever set to true, Diver will save and quit at the end of the current generation.
* logical `validvector`: A flag set by Diver. If this is false, the point in parameter space represented by params is outside the specified parameter boundaries, and should not be evaluated.
* c_ptr `context`: A context pointer, allowing the driving program to pass arbitrary information to func. Can be modified in a call to func, and will retain its value the next time the function is called.

### double precision `lowerbounds`
An array of size `D`, giving the desired lower bounds of the parameter space.

### double precision `upperbounds`
An array of size `D`, giving the desired upper bounds of the parameter space.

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
Evolve discrete parameters as separate populations. Default is `false`. See Sec. 10.2.3 of the paper for
details.

### integer `maxciv`
The maximum number of ‘civilisations’ to run. A civilisation is a full DE run with multiple generations, which terminates either because it has converged or reached generation number `maxgen`. If `doBayesian` is true, Diver will run additional civilisations up to `maxciv` until
the approximate Bayesian evidence has converged; if `doBayesian` is `false`, Diver will simply repeat DE optimisation `maxciv` times, and save the results as a single set of samples. Default value is `2000 if doBayesian else `1`.

### integer `maxgen`
The maximum number of generations for the DE run. Usually the default convergence criterion will cause Diver to end the DE run before
this number has been reached. Default value is `300`.

### integer `NP`
The population size. Larger populations take longer to run but are less likely to become trapped in local minima. Small populations run more quickly because they require fewer likelihood/objective evaluations per generation, but they lack diversity and may converge prematurely. The default is set to `10D`; we recommend that `NP` never be set to less than `D`. If Diver is invoked using MPI, the actual population size will be increased from the requested size until it is a multiple of the number of MPI processes to be used.

### double precision `F`
The mutation scale factor(s); see Secs. 10.1.1 and 10.1.4 of the paper. This should be supplied as an array. The scale factor, and the degree to which the population is spread out, together determine the radius around the population in which new points can be proposed. For this reason, `F` should be smaller than `1`, to help convergence, but not too small, to prevent premature convergence. This option is ignored
when `jDE` or `lambdajDE` is true, and has a default value of `0.7`.

### double precision `Cr`
The crossover rate; see Secs. 10.1.2 and 10.1.4 of the paper. This option encourages mixing between the trial and target vectors, and can
encourage search along individual dimensions. This parameter should be set between `0` and `1`, inclusive.
If it is set to `0`, trial vectors will differ from the target vector along only one dimension. If it is set to `1`, trial vectors will be entirely unrelated to their target vectors. This option  is ignored when `jDE` or `lambdajDE` is true and has a default value of `0.9`.

### double precision `lambda`
A scale factor linking the best target vector in the population to the initial vector chosen for mutation; see Sec. 10.1.4 of the paper. This may take any value between `0` and `1`, inclusive. If `lambda == 0`, the best vector is not used for mutation. If `lambda == 1`, mutation will use the best vector as the starting point for all new vectors. As a result, setting `lambda > 0` will cause DE to optimise more aggressively. This option is ignored when `jDE` or `lambdajDE` is true and has a default value of `0`.
