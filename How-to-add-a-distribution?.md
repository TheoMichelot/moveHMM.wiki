If the distribution that you need to model the step lengths or the turning angles is not included in the package, here are the steps to follow in order to add it in the package. We assume that the density and the random generation functions of the distribution already exist in R.

We take the log-normal distribution for the step length as an example.

__0. Downloading the code__

First, you need to download the archive of the source of the package, [here](http://github.com/TheoMichelot/moveHMM/archive/master.zip), and extract it.

__1. densities.hpp__

Add the density function of the new distribution in the file `src/densities.hpp`. The function must take as arguments a `NumericVector` (vector of quantiles), and two `double`s (parameters of the distribution). It must return an arma::colvec.

Note that distributions with more than two parameters are not currently supported. If the distribution only has one parameter, set a default value for the second one (see e.g. `dexp_rcpp`).

The C++ implementation of `dlnorm` is :

    // [[Rcpp::export]]
    arma::colvec dlnorm_rcpp(NumericVector x, double meanlog, double sdlog)
    {
        arma::colvec res(x.size());

        for(int i=0;i<x.size();i++) {
            res(i) = R::dlnorm(x(i),meanlog,sdlog,0);
            if(!arma::is_finite(x(i)))
                res(i) = 1; // if missing observation
        }

        return res;
    }

Note that we use the function `R::dlnorm`, which is included in Rcpp. A list of the distributions available in Rcpp is available in [this file](http://dirk.eddelbuettel.com/code/rcpp/html/Rmath_8h_source.html).

It is important to take the possible NAs into account, as they would likely yield unwanted results. Besides, the first line, `// [[Rcpp::export]]`, is necessary for the function to be exported by Rcpp.

__2. nLogLike.cpp__

A `map` object is built in `src/nLogLike.cpp` to associate the names of the distributions (given by the user) and the corresponding density functions (needed in the computation of the log-likelihood).

To include a new distribution, add a new line to this object (`funMap`), e.g.

`funMap["lnorm"]=dlnorm_rcpp;`

to associate the distribution "lnorm" to the density function `dlnorm_rcpp`.

Note that the distribution's name must be recognizable by R, and should be the name of the associated R function, without their first letter, e.g. the distribution `lnorm` associated with the R functions `dlnorm`.

__3. parDef.R__

The function `parDef`, in `R/parDef.R`, generates some generation about the model parameters, depending on the distributions used. Namely, it associates a distribution with three characteristics : the number of parameters, the bounds of the parameters (needed for the optimization), and the names of the parameters (optional, for output).

You need to add a block, either for `stepDist` or `angleDist`, which gives this information. For `lnorm`, the following block is included in `stepDist` : 

    "lnorm"={
        # number of parameters (here, 2)
        parSize[1] <- 2 
        # parameters bounds ((-Inf,Inf) for the location, and (0,Inf) for the scale)
        stepBounds <- matrix(c(rep(c(-Inf,Inf),nbStates),rep(c(0,Inf),nbStates)),
                                ncol=2,byrow=TRUE)
        # parameters names
        parNames <- c("location","scale")
    }

__4. fitHMM.R, simData.R, nLogLike.R__

The list of supported distributions is specified in the argument list of the functions `fitHMM` (`R/fitHMM.R`), `nLogLike` (`R/nLogLike.R`), and `simData` (`R/simData.R`), in order to check that the user's input is correct.

When a new distribution is added, its name must then be added to those lists, e.g.

`stepDist=c("gamma","weibull","lnorm","exp")`

__5. Build the package__

The C++ code needs to be compiled, and the package re-built, in order to include the changes above. To do this on Linux in command line, type : 

`R CMD INSTALL --no-mutiarch --with-keep.source path/to/package/moveHMM`

(where the path to the package could be e.g. `~/R/x86_64-pc-linux-gnu-library/3.1/`).