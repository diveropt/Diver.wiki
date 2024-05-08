All the arguments passed to the function `diver()` or `cdiver()`.

# Mandatory Arguments

### double precision function `func()`
The objective function to be minimised, assumed to be positive definite; should generally correspond to the negative log-likelihood for statistical scans. See example driving programs for suggested use. Must take the following arguments:
* double precision `params`: An array of size equal to the sum of `D` (the dimensionality of the parameter space) and `nDerived`, the number of derived quantities to be output in the run.
* integer `fcall`: The total number of calls to `func()`; should be incremented appropriately by `func()`. The value of `fcall` will be saved to the .devo output file. It's not critical for the proper functioning of Diver, but it is a useful metric.
* logical `quit`: A flag set by the objective function. If this is ever set to true, Diver will save and quit at the end of the current generation.
* logical `validvector`: A flag set by Diver. If this is false, the point in parameter space represented by params is outside the specified parameter boundaries. Evaluation of the objective function can safely be skipped (and should, for performance reasons).
* c_ptr `context`: A context pointer, allowing the driving program to pass arbitrary information to `func()`. Can be modified in a call to `func()`, and will retain its value the next time the function is called.

### double precision array `lowerbounds`
An array of size `D`, giving the desired lower bounds of the parameter space.

### double precision array `upperbounds`
An array of size `D`, giving the desired upper bounds of the parameter space.

# Optional Arguments
These will generally default to sensible values if left unspecified. However, note that the default differential evolution control parameters include an aggressive optimisation strategy (`lambdajDE`) and a small population size (10 times the number of dimensions). This will result in a fast run time but may not be optimal for your problem!

### character `path`
The path to which output files should be saved. This argument is mandatory unless `disableIO` is `true`.

## Parameter Space Options

### integer `nDerived`
The number of derived quantities to be calculated by the likelihood/objective function.
If `outputSam` is true, these are saved in human-readable format along with the original parameters
in a .sam file. Default value is `0`.

### double precision array `bestFitParams`
An array which be modified by diver to contain the best-fit parameters at the end of the code's run. Must have length `D`.

### double precision array `bestFitDerived`
An array which be modified by diver to contain the derived parameters for the best-fit point at the end of the code's run. Must have length `nDerived`.

### integer `nDiscrete` (cdiver only!)
The number of discrete dimensions. Must match the size of `discrete`. This parameter is only required when using the C/C++ implementation of Diver, and should not be used with Fortran.

### integer array `discrete`
A vector listing all dimensions of the parameter space that should be treated as discrete parameters. Note that the indexing starts from 1. Default value is `empty`. See [Discrete Parameters](https://github.com/patscott/Diver/wiki/Discrete-Parameters) for more details.

### logical `partitionDiscrete`
Evolve discrete parameters as separate populations. Default is `false`. See [Discrete Parameters](https://github.com/patscott/Diver/wiki/Discrete-Parameters) for more details.

## Iteration Count Options

### integer `maxciv`
The maximum number of ‘civilisations’ to run. A civilisation is a full DE run with multiple generations, which terminates either because it has converged or reached generation number `maxgen`. If `doBayesian` is true, Diver will run additional civilisations up to `maxciv` until
the approximate Bayesian evidence has converged; if `doBayesian` is `false`, Diver will simply repeat DE optimisation `maxciv` times, and save the results as a single set of samples. Default value is `2000 if doBayesian else `1`.

### integer `maxgen`
The maximum number of generations for the DE run. Usually the default convergence criterion will cause Diver to end the DE run before
this number has been reached. Default value is `300`.

## Differential Evolution Control Parameters

### integer `NP`
The population size. Larger populations take longer to run but are less likely to become trapped in local minima. Small populations run more quickly because they require fewer likelihood/objective evaluations per generation, but they lack diversity and may converge prematurely. The default is set to `10D`; we recommend that `NP` never be set to less than `D`. If Diver is invoked using MPI, the actual population size will be increased from the requested size until it is a multiple of the number of MPI processes to be used.

### double precision array `F`
The mutation scale factor(s); see Secs. 10.1.1 and 10.1.4 of the paper. This should be supplied as an array. The length of the array represents the number of desired population vectors to construct each target vector, and correspondingly, the number in the differential evolution strategy, eg 'rand/1/bin' vs 'rand/2/bin'. The scale factor(s), and the degree to which the population is spread out, together determine the radius around the population in which new points can be proposed. For this reason, `F` should be smaller than `1`, to help convergence, but not too small, to prevent premature convergence. This option is ignored
when `jDE` or `lambdajDE` is true, and has a default value of `(0.7)`.

### double precision `Cr`
The crossover rate; see Secs. 10.1.2 and 10.1.4 of the paper. This option encourages mixing between the trial and target vectors, and can
encourage search along individual dimensions. This parameter should be set between `0` and `1`, inclusive.
If it is set to `0`, trial vectors will differ from the target vector along only one dimension. If it is set to `1`, trial vectors will be entirely unrelated to their target vectors. This option  is ignored when `jDE` or `lambdajDE` is true and has a default value of `0.9`.

### double precision `lambda`
A scale factor linking the best target vector in the population to the initial vector chosen for mutation; see Sec. 10.1.4 of the paper. This may take any value between `0` and `1`, inclusive. If `lambda == 0`, the best vector is not used for mutation. If `lambda == 1`, mutation will use the best vector as the starting point for all new vectors. As a result, setting `lambda > 0` will cause Diver to optimise more aggressively. This option is ignored when `jDE` or `lambdajDE` is `true` and has a default value of `0`.

### logical `current`
Use the current target vector as a base for mutation; see Sec. 10.1.4 of the paper. This option is ignored when jDE or lambdajDE is true and has a default value of `false`.

### logical `expon`
Use exponential crossover instead of binomial; see Sec. 10.1.4 of the paper. This option is ignored when `jDE` or `lambdajDE` is `true` and has a default value of `false`.

### integer `bndry`
Controls the behaviour when trialvectors are outside the allowed boundaries of the parameter space. Should be set to an integer between
1 and 4:
* `1` (‘brick wall’): points outside the boundaries are rejected during the selection phase.
* `2` (‘random reinitialisation’): For each point outside the bounds, a random new valid point is chosen.
* `3` (‘reflection’): points outside the boundaries are reflected across the limits so that they land inside. This option is recommended if full exploration of the edges of parameter space is desired.
* `4` or larger (none): boundary conditions are not enforced. This may lead to the population drifting away from the initially specified region of parameter space, and should be used with caution.
The default value is `1` (‘brick wall’).

### logical `jDE`
Use self-adaptive rand/1/bin differential evolution, as described in section 10.2.2 of the paper. If this option is true, the values set for `F`, `Cr`, `lambda`, `current`, and `expon` are ignored. This option is ignored when `lambdajDE` is `true`. The default value is `true`.

### logical `lambdajDE`
Use self-adaptive rand-to-best/1/bin differential evolution, as described in section 10.2.2 of the paper. If this option is `true`, the values set for `F`, `Cr`, `lambda`, `current`, `expon`, and `jDE` are ignored. If less aggressive optimisation is required, we recommend that this be turned off, and `jDE` used instead. This option supersedes `jDE` if both are `true`. The default value is `true`.

## Convergence Options

### double precision `convthresh`
The threshold for convergence of one differential evolution population (a ‘civilisation’). The smoothed fractional improvement in the population over successive generations must drop below this value for a population to achieve convergence. Assuming that the likelihood/objective function `func()` has been chosen to return $\ln L$, the smoothed fractional improvement in the mean is defined as:
$$\delta_\text{smooth} =  \frac{1}{n} \sum_{i=j}^{j-n+1} \left(1 - \frac{ \sum_\text{population} \ln L_{i-1} }{ \sum_\text{population} \ln L_{i} } \right)$$
where $i$ is the generation index, $j$ is the current generation number, and $n$ is the population smoothing length, given by `convsteps`.
The default value of `convthresh` is `0.001`.

### integer `convsteps`
The number of generations over which to smooth the fractional improvement of the mean population value of the likelihood/objective function when testing for convergence. The default value is `10`.

### logical `removeDuplicates`
Remove duplicate vectors within a single generation. Turning this on is generally good for population diversity. The default value is `true` unless `jDE`, `lambdajDE` or `current` is `true`, since these mutation strategies are extremely unlikely to produce duplicates. However, if MPI is enabled, `removeDuplicates` defaults to `true` no matter the mutation strategy, as it is a useful debug check against some MPI problems.

## Bayesian Evidence Options

### logical `doBayesian`
Estimate posterior weights of population members, and the natural log of the Bayesian evidence $\ln Z$; see Sec. 10.2.5 of the paper. Default value is `false`.

### double precision function `prior()`
The prior function to be accounted for in approximate Bayesian computations; see Sec. 10.2.5 of the paper. Required if `doBayesian` is `true`, ignored otherwise.

### integer `maxNodePop`
The population above which to perform node division in the binary spanning tree used to estimate posterior weights; see Sec. 10.2.5 of the paper. Ignored unless `doBayesian` is `true`; default value is `1.9`.

### double precision `Ztolerance`
The fractional uncertainty in $\ln Z$ taken to indicate convergence of the evidence; Sec. 10.2.5 of the paper. Ignored unless `doBayesian`
is `true`; default value is `0.01`.

## Save and Resume

### integer `savecount`
The number of generations that should pass between periodic saves of the population. The default value is `1`, i.e. every generation is saved.

### logical `resume`
Resume from a previous run. Default is `false`.


## Population Initialisation Options

### integer `init_population_strategy`
Strategy to employ when initialising the first generation. Should be set to an integer between `0` and `2`:
* `0` (‘one-shot’): initialise each member of the first generation to a different random point drawn from between the stated lowerbounds and upperbounds, without regard to its fitness.
* `1` (‘n-shot’): draw candidate initial population members randomly from between lowerbounds
and upperbounds. Accept a candidate if its function value is below max_acceptable_value, otherwise attempt to draw an alternative candidate. Continue until max_initialisation_attempts is reached, then if a good candidate has still not been found, accept the next candidate without
regard to its fitness. 
* `2` (‘fatal n-shot’): as per 1, but throw a hard error if max_initialisation_attempts is reached when initialising any member of the first generation.

Default value is `0` (‘one-shot’).

### logical `discard_unfit_points`
During runtime, recalculate any trial vector whose fitness is above `max_acceptable_value`. Likely incompatible with any objective function that makes MPI calls of its own. Default value is `false`.

### integer `max_initialisation_attempts`
Maximum number of times to try to find a valid vector when initialising each member of the initial population if `init_population_strategy > 0`; ignored otherwise. Default value is `10000`.

### double precision `max_acceptable_value`
The cutoff value of the objective function below which to consider a candidate initial population member ‘acceptable’ if `init_population_strategy > 0`; ignored otherwise. Default value is `10^6`.

## IO Options

### logical `disableIO`
Disables all IO functions. Default is `false`

### logical `outputRaw`
Write raw values to an output.raw file. Defaults to the opposite of `disableIO`.

### logical `outputSam`
Write samples and derived quantities in an output .sam file. Even if this is false, the .sam file will still be written if discrete
is non-empty (still true?). Defaults to the opposite of `disableIO`.

## Other Options

### integer `seed`
Seed used for random number generation; a non-positive or absent value seeds from the system clock. Default behaviour is to use the system clock.

### integer `verbose`
The amount of information to print to screen. Recognised values are:
* `0` (‘Quiet’): Only error messages will be printed.
* `1` (‘Laconic’): Prints warning messages and a summary at the beginning and end.
* `2` (‘Chatty’): Prints civilisation-level and basic generation-level information.
* `3` or larger (‘Verbose’): Prints detailed information for each generation.

Default value is `1` (‘Laconic’).

### c_ptr `context`
A raw void callback pointer, used to pass information from the driver program to the objective function. This is typically used to pass an external function address, which the objective function then uses to help with its evaluation. Default value is a C null pointer.



