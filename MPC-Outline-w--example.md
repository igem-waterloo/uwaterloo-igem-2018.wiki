Model Predictive Control is a Dynamic Control system which predicts the future state of your system based on a model.

The goal is to solve something called the optimal control problem, which comes down to minimizing a certain number J called the 'cost'.

There are a couple of objects we will have:

- The predicted trajectory of the system. This is what will happen to the ratio if we do nothing.

- The measured output of the system. This is what we get when we measure the ratio.

- The reference trajectory. This is the path we want the system to take in order to get to the desired ratio. There are a few extra features we can have when it comes to the reference trajectory: It is possible to have something called a "deadband" where we allow the ratio to vary by a certain amount without imposing extra cost.

- The predicted control. This is what the machine wants to do in the future based on all of the data we have. If the measured output follows our predictions, the predicted control will not change. This is reevaluated at each time-step.

- The past control. This is what the machine has done in the past.

- The prediction horizon. This is how far into the future the predicted control and trajectory go. Having a large horizon allows the machine to create a more precise`` prediction.

[Here is an image of what I mean.](https://imgur.com/a/Sq1Tu51)

https://www.youtube.com/watch?v=DFqOf5wbQtc This video goes over it pretty well.

There is another video on the python implementation of MPC here: https://www.youtube.com/watch?v=Gh8R4PVg1Zc. They use the following library: http://gekko.readthedocs.io/en/latest/.

Some important libraries we need are:

Gekko (Predictive control library), numpy, and matplotlib

Here is an example from the gekko docs:

```python
from gekko import GEKKO
import numpy as np
import matplotlib.pyplot as plt  

m = GEKKO()
m.time = np.linspace(0,20,41)

# Parameters for model
mass = 500
b = m.Param(value=50)
K = m.Param(value=0.8)

# Manipulated variable (in our system it will be the light intensity)
p = m.MV(value=0, lb=0, ub=100)
p.STATUS = 1  # allow optimizer to change
p.DCOST = 0.1 # smooth out changes in intensity
p.DMAX = 20   # slow down changes in intensity

# Controlled Variable (in our system it will be the ratio)
v = m.CV(value=0)
v.STATUS = 1  # add the SP to the objective
m.options.CV_TYPE = 2 # squared error
v.SP = 40     # set point
v.TR_INIT = 1 # set point trajectory
v.TAU = 5     # time constant of trajectory

# Process model (this is a model for car acceleration)
m.Equation(mass*v.dt() == -v*b + K*b*p) #a differential equation in terms of our controlled variable

m.options.IMODE = 6 #this puts the library in MPC mode
m.solve(disp=False) #this finalizes our controller for this prediction cycle

# get additional solution information
import json
with open(m.path+'//results.json') as f:
    results = json.load(f)

#plotting the results
plt.figure()
plt.subplot(2,1,1)
plt.plot(m.time,p.value,'b-',label='MV Optimized')
plt.legend()
plt.ylabel('Input')
plt.subplot(2,1,2)
plt.plot(m.time,results['v1.tr'],'k-',label='Reference Trajectory')
plt.plot(m.time,v.value,'r--',label='CV Response')
plt.ylabel('Output')
plt.xlabel('Time')
plt.legend(loc='best')
plt.show()
```