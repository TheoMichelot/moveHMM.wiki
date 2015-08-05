* Include the **log-normal distribution** for the step length. The package will not need to be extremely flexible, so it is okay to keep a limited list of distributions, and implement them in C++. We can write a little example to explain how it is possible to include a new distribution if necessary (which files to edit...).

* Write a high-level **decode() function**, called on a moveHMM object, which takes care of the post-processing : states probabilities, viterbi, residuals...

* The **hessian** of nLogLike should be returned by fitHMM (do we want confidence intervals?).

* In the plot of the fitted HMM, it should be possible to visualize the relationship between the transition probabilities and the covariates. e.g. fixing every covariates but one at their mean, and plot the t.p. as functions of the one we are interested in.

* The **example.RData** file should be used for minor examples only (for functions not intended to be used by the user), but extensive examples should be given for the high-level functions (simData, fitHMM, preData, decode, maybe the plotting).

* The examples duration should really be kept to a minimum.

* Keep the **S3 classes** system, setting our class as default to use for generic methods.

* Include a **"verbose"** argument to the fitting function, which defines the output of nlm (print.level).

* Hide **nlm warnings**, but return an error code, s.t. it returns different values if a) there is no warning, b) there are only "NA/Inf replaced by maximum value", and c) there are other warnings.

* Start writing an **enhancements list** with features that we want to keep for the second round.

* We need **real data** to analyse, possibly big data to demonstrate the package's speed. Movebank?

* No need to include input data check for **outliers**, the plot is enough.

* Add a **verification step** for the data provided in fitHMM : is it within the bounds? 