Hello! This is the place where we will be documenting the features of the two signal processing algorithms we are considering. These algorithms are the PID (Proportional/Integral/Derivative) model and the MPC (Model Predictive Control) model.


***


A useful paper on the topic is [Melias-Argeitis et al. (2016)](https://www.nature.com/articles/ncomms12546).

**Nonlinear MPC:**
http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.568.5312&rep=rep1&type=pdf

"NMPC applications have in the past been mostly used in the process and chemical industries with comparatively slow sampling rates"

https://ieeexplore.ieee.org/document/7526060/ "Sparse preconditioning for model predictive control"

Preconditioning is where you apply some "preconditioner" (ie. a certain linear transform) to the model in order to make it more suitable for your control algorithm to work with.
- Reduces condition number -> how sensitive the controller is to a perturbation

Predictive horizon: Quantity for matching control system with the in-out lag. Here is a paper on estimating it:

https://www.sciencedirect.com/science/article/pii/S1474667016314550

Heres a youtube video on MPC

https://www.youtube.com/watch?v=gMOcBSmjdkQ

Heres how wikipedia defines the cost function for our model:

<a href="https://www.codecogs.com/eqnedit.php?latex=J=\sum&space;_{i=1}^{N}w_{x_{i}}(r_{i}-x_{i})^{2}&plus;\sum&space;_{i=1}^{N}w_{u_{i}}{\Delta&space;u_{i}}^{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?J=\sum&space;_{i=1}^{N}w_{x_{i}}(r_{i}-x_{i})^{2}&plus;\sum&space;_{i=1}^{N}w_{u_{i}}{\Delta&space;u_{i}}^{2}" title="J=\sum _{i=1}^{N}w_{x_{i}}(r_{i}-x_{i})^{2}+\sum _{i=1}^{N}w_{u_{i}}{\Delta u_{i}}^{2}" /></a>

xi is the i'th control variable (input)

ri is the i'th reference variable (what we hope to achieve)

ui is the i'th manipulated variable (representing the output signal ie. pulse width)

wxi is the weighting of that variable

wui is the coefficient "penalizing big changes in ui"

From https://en.wikipedia.org/wiki/Model_predictive_control

**Implementation:**

https://www.mathworks.com/help/mpc/ug/choosing-sample-time-and-horizons.html
- this website contains info on how to set up an MPC system

***

Currently, Michael is working on this document