
## STRUCTURE

Input : data frame of tracking data

    ID    DATE    LON    LAT    x1    x2    ...    xN (covariates)


Data preprocessing

    - Function turningAngle(x, y, ...)

    - Function stepLength(x, y, type=c('GCD','euclidean'), ...)

    - Function prepHMM(x, y, ...) {

        turningAngle(...)

        stepLength(...)

    } -> class moveData


plot.moveData()

    - map of observations

    - time series of step lengths and turning angles


Fitting the model

    - Function n2w(param)

    - Function w2n(param)

    - Function trMatrix(formula, data, ...)

    - Function allProbs(stepData, turnData, stepPdf, turnPdf, ...) {

        For each state i :

            allProbs[,i] <- stepPdf(stepData)*turnPdf(turnData)

    }

    - Function mllk(param, data, ...) {

        call to above functions

    }

    - Function fitHMM(formula, data, nbStates, stepPdf=c('dgamma',dweibull',...), turnPdf=c('dvm',...), ...) {

        call to optimizer

    } -> class moveHMM


Class moveHMM methods:

    plot.moveHMM()
    
    summary.moveHMM()

    print.moveHMM()

    AIC.moveHMM()

    predict.moveHMM()


## IDEAS

* Starting values

For the fit, which starting values to choose? The idea is to offer an option to the user : either they specify starting values, or we generate them (fitting a mixture model - no state dependence - beforehand).

* Parameters

How to avoid defining 20 different n2w/w2n functions? Would it be possible e.g. to store parameters in special data structures with their bounds? Then, the n2w function knows which scale to use.

* Object moveHMM

The object returned by the fitting function needs to be designed carefully, so that it is then easy to post-process it to get all the info that we want in the output functions.

* Model comparison

The user can fit the models one at a time and then compare them using AIC/BIC, e.g. to infer on the influence of a covariate (fit w/ or w/o it).

* Data check

We might want to warn the user if an observation seems off (way above standard deviation e.g.).

* Vignette & paper

Use a real data example to show how the package is used. We should emphasize on the speed of our package, and possibly demonstrate an example with a lot of data - to illustrate how quick it is.

* Simulation tool

Possibly include a simulation tool which allows to choose the distributions and parameters, then simulates observations and returns an object of type moveData.

* Output

It would be best to stay as close as possible to the output of lm/glm packages, for the functions moveHMM.summary, moveHMM.print, etc.
