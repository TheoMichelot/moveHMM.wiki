__To do__

* More precise error messages if wrong number of parameters in fitHMM (and simData?).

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