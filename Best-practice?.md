Here is a list of design choices that we should ponder, as they might influence the ease of use and/or the ease of maintenance of the package.

* Use of `data/ex.RData` to shorten examples and tests. Is it useful for us? Is it helpful for the user?

* Use of generic functions. Pre-existing (plot, print, AIC), and custom (pseudoRes, stateProbs, decode,...). Is it useful to use S3 class methods? (in particular the latter)

* Is it okay/useful to export the Rcpp density functions just to test them? (comparison with R density functions in `tests/testthat/test_densities.R`)

* Do we want to follow those conventions : https://google-styleguide.googlecode.com/svn/trunk/Rguide.xml ?