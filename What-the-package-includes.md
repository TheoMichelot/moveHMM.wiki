Here is a list of features included in the package.

__USER EXPERIENCE__

* Preprocessing of tracking data into movement data. Computes step lengths and turning angles from a series of coordinates (either cartesian or longitude/latitude).

* Model fitting. Fits an HMM to movement data, using MLE. Includes a wide range of options : 
  - gamma, weibull, lnorm, and exp distributions for step lengths;
  - zero-inflation for step lengths;
  - vm and wrpcauchy distributions for turning angles;
  - option to estimate the angle mean;
  - option to only consider step lengths;
  - formula for the link between transition probabilities and covariates;

* Data visualization. The function plot.moveData displays a map of the observations, as well as time series and histograms of the step lengths and turning angles.

* Model visualization. The function plot.moveHMM displays a map of the observations, coloured by states, as well as plots of the estimated density functions. It also plots the transition probabilities as functions of each covariate.

__DOCUMENTATION__

* All R functions are documented.

* Examples are included in the documentation of all important functions. The examples of functions which are not meant to be used by the users are based on the lazy loaded object example.RData (to keep them as short as possible). The examples of functions which are meant to be used by the users are more explicit and didactic.

__UNIT TESTING__

Unit testing is included, to check the output of all the R functions. Its main purpose is to check that, e.g.
  - errors are thrown when the arguments don't have the correct format;
  - the function's output has the right format, or the right value;
  - special/extreme cases work as expected...

Unit tests are based on the object example.RData.

__IMPLEMENTATION DETAILS__

* Each user-level function checks carefully its arguments for abnormal values.

* Most functions are generic to all distributions (for steps and angles). The list of functions to modify in case an new distribution is added is in <https://github.com/TheoMichelot/moveHMM/wiki/How-to-add-a-distribution%3F>.

* The main part of the likelihood computation is implemented in C++. All density functions are implemented in C++ in the file `src/densities.hpp`.