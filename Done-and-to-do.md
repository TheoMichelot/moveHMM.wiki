### General

All functions are documented.

The arguments are checked in the following functions : fitHMM, moveData, nLogLike, plot.moveData, prepData, simData (functions which can be called directly by the user).

The simulation, preprocessing, and fitting can deal with data including only step lengths (no turning angles).

A formula can be specified for the covariates.

Are included : gamma, weibull, exponential, von Mises, and wrapped Cauchy distributions, as well as zero-inflation (for the step length).

Unit testing is implemented for most functions.

Some simulated data and results are stored in data/example.RData, and loaded from each function's documentation and tests (this makes the examples much shorter and avoid repetition).


**To do** : Write unit testing for nLogLike_rcpp and allProbs_rcpp.

Identify bottlenecks.

Find out why estimation of angle mean does not work.

Add an option to compute starting values automatically.

### Functions

* **viterbi**

Computes the most probable states sequence.

**To do** : make sure it works with angleDist=="NULL", and include zero inflation.

* **prepData**

Computes step lengths and turning angles, from coordinates. Can deal with longitude/latitude and euclidean coordinates. Can deal with NULL ID (= only one animal). Checks for possibly abnormal observations, and warns the user if any are found.

**To do** : Think about the output (moveData class), and how to make it as convenient as possible.


* **simData**

Simulates HMM observations and covariates values. Can deal with gamma, weibull, exponential, von Mises, and wrapped Cauchy distributions, as well as zero-inflation (for the step length).

**To do** : Simulate covariates in a more clever way? (so far, random normal draws) Think about the output, as for prepData.

* **plot.moveData**

Plots a few graphs from a moveData object : a map, plots of the steps/angles series, and histograms of steps/angles. Has two options : either compact (all animals' observations at once on the map) or not.

**To do** : Replace the histogram of angles by a rose plot or other circular density plot.

Add an argument "add", s.t. the map is added above an existing plot if set to TRUE.

* **n2w**

Scales the parameters to R, for unconstrained optimization. Can deal with all scales.


* **w2n**

Scales the parameters back to their natural interval. Can deal with all scales.

* **trMatrix**

Generates the time-varying transition probability matrices, from the covariates values and the regression coefficients. Written in C++.

* **allProbs**

Computes the matrix of joint probabilities. Can deal with all distributions. Is included optional zero-inflation for the step length distribution.

**To do** : Consider writing it in C++ (parts of it?)

* **nLogLike**

Computes the negative log-likelihood. Can deal with all the distributions. The forward loop is written in C++.

* **fitHMM**

Estimates the MLE of the parameters, using nlm. Can deal with all the distributions. Option to estimate the turning angle mean.

**To do** : Think carefully about the input and the output. If this is the function that the user will call, it needs to be as convenient as possible. 

A class moveHMM should be defined, and this function should return a moveHMM object. The class moveHMM must be designed carefully, to allow for methods such as print, plot, summary, AIC, predict...

We should think about the arguments of nlm, namely "print.level", and "iterlim".