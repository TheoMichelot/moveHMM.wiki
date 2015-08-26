__To do__

* Explicitly state :
  - how the covariates are linked to the beta matrix; (vignette)
  - that the Gamma distribution expects mean, sd; (doc+vignette)
  - what parameters each distribution expects; (doc+vignette)
  - when zero-inflation should be included; (vignette)
  - when stationarity should (or should *not*) be included; (vignette)
  - which optimizer is used, and with which options; (vignette)

* Syntax check : 
  - explicit variables names;
  - homogeneous notations;
  - homogeneous/clear indentation;
  - explicit indices names;
  - put spaces around most binary operators, and before opening bracket (except function call);

* Functions definition check : 
  - homogeneous arguments order;
  - relevant and consistent default values for arguments;

* Documentation check : 
  - describe each function in more detail;
  - add examples to all user functions (plot...);
  - argument description homogeneity;
  - arguments order;

* Comments check : 
  - add comments to the C++ code, to present each function quickly;
  - add comments to any non-trivial pieces of code;

* Installation tests : 
  - try to install from scratch using command line in Linux;
  - try to install from scratch using ??? in Windows;
  - run R CMD check on Arch, Ubuntu, Windows, ...

* Compute confidence intervals.

* Find a way to plot the decoded model (add parameter to include states probs + confidence intervals + ...).

__Possible enhancements__

* Parallelize the C++ code.

* Replace the histograms of angle distributions by rose plots or circular densities plots.

* Include more graphical parameters, e.g.
  - an "add" option to plot.moveData;
  - more flexible xlim/ylim options;
  - possibility to pass a palette as argument, to determine the different colors used.