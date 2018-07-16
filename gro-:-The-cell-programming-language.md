
The gro framework is intended to be used in synthetic biology to prototype distributed, multicell behaviors and check that, logically, the local interaction rules you specify produce the desired global result. 

The language allows behaviors to be specified at whatever level of abstraction makes sense: from high level code, to low level biomolecular interations.

Simulations can be run on programs written in the gro language (similar to C) on the gro GUI.

***


## Features

* ### Simulating Growth :
By default, gro defines 10 pixels in the window to be 1 μm.
The cell grows until it is approximately doubled in volume (of its initial size), at which point it divides.
When the cell divides, it produces two cells of approximately the same size, but with a bit of randomness. One cell might get 51% or the old volume, the other 49%.


* Signals : 
To allow you to explore multi-cell behaviors, gro allows cells to send and receive signals via diffusing molecules, such as you might find with quorum sensing molecules.When you declare a signal, you specify its diffusion rate and its degradation rate


* ### Production, dilution and degradation : 
Suppose you start with a single cell with 1000 copies of GFP in it and also assume that, for whatever reason, the GFP is neither being produced nor degraded. As the cell grows, the GFP becomes more dilute. When it divides, some number of the GFP molecules end up in the parent, the rest in the daughter. After enough divisions, there will 0 or 1 copies of GFP in each cell.


* ### Evolution : 
If you are interested in directed evolution and you have a model of how your system will evolve, you can code it up in gro. 


***

### Useful Functions

* To instantiate a new simulated E. coli cell, you use the ecoli function. 
* dt: This number is set to the simulated time step, in minutes. 
* gfp_saturation_min" and "gfp_saturation_max": The saturation levels for rendering reporters. You can replace gfp with rfp, yfp and cfp in the above for red, yellow and cyan rendering. 

GFP expression values for each iteration in the simulation can be exported as csv


***


### Pros/Cons for our project: 

👍 
* Initiate two e-coli populations at once
* Control simulated time step, size at which cell division occurs, cell death, maximum cells in the co-culture etc for each population separately.
* Record gfp expression values for each cell (based on our program) 
* Export the expression values to csv
* Control dilution and degradation rates


👎 
* gro does not have a built-in function for response to external signals (light). We will have to write our own module 
* We may have problems programming metE/methionie levels since gro does facilitate intracellular functions 


Other syntax/expressions are similar to C

For Details : [http://depts.washington.edu/soslab/gro/docview.html#](gro)


***
