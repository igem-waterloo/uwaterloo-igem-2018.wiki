Model Predictive Control is a Dynamic Control system which predicts the future state of your system based on a model.

The goal is to solve something called the optimal control problem, which comes down to minimizing a certain number J called the 'cost'.

There are a couple of objects we will have:

- The predicted trajectory of the system. This is what will happen to the ratio if we do nothing.

- The measured output of the system. This is what we get when we measure the ratio.

- The reference trajectory. This is the path we want the system to take in order to get to the desired ratio. There are a few extra features we can have when it comes to the reference trajectory: It is possible to have something called a "deadband" where we allow the ratio to vary by a certain amount without imposing extra cost.

- The predicted control. This is what the machine wants to do in the future based on all of the data we have. If the measured output follows our predictions, the predicted control will not change. This is reevaluated at each time-step.

- The past control. This is what the machine has done in the past.

- The prediction horizon. This is how far into the future the predicted control and trajectory go. Having a large horizon allows the machine to create a more precise prediction.

[Here is an image of what I mean.](https://imgur.com/a/Sq1Tu51)

https://www.youtube.com/watch?v=DFqOf5wbQtc This video goes over it pretty well.

There is another video on the python implementation of MPC here: https://www.youtube.com/watch?v=Gh8R4PVg1Zc. They use the following library: http://gekko.readthedocs.io/en/latest/.

Some important libraries we need are:

Gekko (Predictive control library), numpy, and matplotlib