* Is it relevant to compute angles from longitude/latitude values?
* In the plot.moveData function, what is the best way to draw a map? Should we pass the x/y values to the moveData object and plot those? Should we only pass the step/angle values (and the starting point e.g.) to the moveData object, and then re-compute the coordinates from that? What happens if longitude/latitude are provided?
* How to include a library by default when the package is loaded? Namely : "sp" (spDistsN1), "circStats" (rvm, rwrpcauchy), "Rcpp".
* What is a meaningful way to simulate covariates? (in simData.R)
* How to take the zero-inflation into account in the computation of allProbs?
* Where should we write the list of supported distributions in the documentation? (to avoid writing the list in each file using those)

Answered questions:
* How to include a library by default when the package is loaded? Namely : "sp" (spDistsN1), "circStats" (rvm, rwrpcauchy), "Rcpp".

> Depends: CircStats, sp  
> Imports: Rcpp  
> LinkingTo: Rcpp, RcppArmadillo
