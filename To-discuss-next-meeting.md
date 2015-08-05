* Generic function overloading doesn't seem to be the way to go (devtools gives a warning + plot.moveData uses dataframe plot instead of moveData plot ...)

* Where should we write the list of supported distributions? (to avoid writing them in each file's documentation)

* Is there a way to prevent nlm's warnings? (NA/Inf replaced by maximum positive value)

* What options to choose for nlm? What kind of output do we want (if any) during the optimization?

* How to check abnormal values in the data? 4*sd doesn't seem so relevant ...

* Do we want the package to be easily extendible to other distributions?

* Parallelize the code?

* Which map packages are used for this kind of study? (to adapt plot.moveData)

* Is there a convention in R for the value of a string to indicate NULL? ("n"?)

* What should the user-called functions look like? Are prepData and fitHMM good choices as they stand?

* Is it a good idea to use exampe.RData?