* **prepData**

Computes step lengths and turning angles, from coordinates. Can deal with longitude/latitude and euclidean coordinates.

**To do** : Think about the output (moveData class), and how to make it as convenient as possible. Add a verification step, to warn the user of a possibly wrong observation.

* **simData**

Simulates HMM observations and covariates values. Can deal with gamma, weibull, exponential, von Mises, and wrapped Cauchy distributions, as well as zero-inflation (for the step length).

**To do** : Simulate covariates in a more clever way? (so far, random normal draws) Think about the output, as for prepData.

* **plot.moveData**

Plots a few graphs from a moveData object : a map, and plots of the steps/angles series. Has two options : either compact (all animals' observations at once) or not.

**To do** : Think about the best way to display the information, to make it readable. The definition of moveData will depend on that.

Add an argument "add", s.t. the map is added above an existing plot if set to TRUE.

* **n2w**

Scales the parameters to R, for unconstrained optimization. Can deal with all scales.


* **w2n**

Scales the parameters back to their natural interval. Can deal with all scales.

* **trMatrix**

Generates the time-varying transition probability matrices, from the covariates values and the regression coefficients. The computation is vectorized.

**To do** : Consider a declaration using a formula and data. What are the pros and cons? Consider writing it in C++.

* **allProbs**

Computes the matrix of joint probabilities. Can deal with all distributions. Is included optional zero-inflation for the step length distribution.

**To do** : Consider writing it in C++.

* **nLogLike**

Computes the negative log-likelihood. Can deal with all the distributions. The forward loop is written in C++.

* **fitHMM**

Estimates the MLE of the parameters, using nlm. Can deal with all the distributions. Option to estimate the turning angle mean.

**To do** : Think carefully about the input and the output. If this is the function that the user will call, it needs to be as convenient as possible. 

A class moveHMM should be defined, and this function should return a moveHMM object. The class moveHMM must be designed carefully, to allow for methods such as print, plot, summary, AIC, predict...

We should think about the arguments of nlm, namely "print.level", and "iterlim".

We must add an option to compute starting values automatically.