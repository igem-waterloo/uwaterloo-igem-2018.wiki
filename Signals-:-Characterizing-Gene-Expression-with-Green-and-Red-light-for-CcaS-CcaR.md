The Ccas-Ccar system is green light activated and red light deactivated.

### Light Tube Array and Gene Expression
To control gene expression dynamics with light signals, an instrument called Light Tube Array (LTA) is used. The LTA contains independently programmable blue, green, red and far-red LEDSs that deliver calibrated intensities of each wavelength to each of 64 standard test tubes. 

***

* Experiments revealed that _expression from CcaS-CcaR increases with green light intensity up to the LTA maximum of 4.03 W/m2_  with a response that is fit well by a Hill function 
(Hill coefficient n = 2.8 ± 0.4; values are ± the standard error of the fit) containing an additional linear term.
* Measurements also revealed that red light competitively inhibits activation by green light 
![](https://www.nature.com/articles/nmeth.2884/figures/2)
[Mean Fluorescence with green and red light ](![](https://www.nature.com/articles/nmeth.2884/figures/2))


### Green Light 

Steady state protien expression from the CcaS-CcaR system was ploted with an increasing intensity of input light Green

Red light was held at a constant of 1.05 W/m^2 for all experiments. 

[Data](https://docs.google.com/spreadsheets/d/1NhgtMNKUeMbzN7ILa1YAytrTuxAQrahoprZ5604VytU/edit#gid=1185162462)



![](https://github.com/ShreyaPrasad31/For_igem_curve_fitting/blob/master/g1.PNG)

To capture the trend of the data and assign a single function across the entire range, curve fitting was performed. 
A negative exponential curve fits the data well with the following attributes and values:

Exponential Function:  a + b^exp(c^x)

*  R^2 = 0.96

R^2 is a statistic that will give some information about the goodness of fit of a model.
In regression, the R^2 coefficient of determination is a statistical measure of how well the regression predictions approximate the real data points. An R^2 of 1 indicates that the regression predictions perfectly fit the data.

*  Mean Squared Error = 3.8



The mean squared error (MSE) or mean squared deviation (MSD) of an estimator measures the average of the squares of the errors—that is, the average squared difference between the estimated values and what is estimated.
The smaller the MSE, the better it is. 

* Fit Parameters: 
 1. a :  76.6
 2. b : -71.2
 3. c : -0.005

![](https://github.com/ShreyaPrasad31/For_igem_curve_fitting/blob/master/g2.PNG)


### Red Light 

The same analysis was done with red-light intensity (_Currently data is not available for CcaS-CcaR, expression values for Cph8-OmpR were used_) 

Exponential Function:  a + b^exp(c^x)

*  R^2 = 0.96

*  Mean Squared Error = 5.2

* Fit Parameters: 
 1. a :  23.98
 2. b :  94.1
 3. c : -0.007

![](https://github.com/ShreyaPrasad31/For_igem_curve_fitting/blob/master/r1.PNG)

<div>
<a href="https://plot.ly/~Shreya_ubilab/48/?share_key=bJygWCjkTMGNiYnmAdwnP4" target="_blank" title="Plot 48" style="display: block; text-align: center;"><img src="https://plot.ly/~Shreya_ubilab/48.png?share_key=bJygWCjkTMGNiYnmAdwnP4" alt="Plot 48" style="max-width: 100%;width: 600px;"  width="600" onerror="this.onerror=null;this.src='https://plot.ly/404.png';" /></a>
<pre><code>
    <script data-plotly="Shreya_ubilab:48" sharekey-plotly="bJygWCjkTMGNiYnmAdwnP4" src="https://plot.ly/embed.js" async> 
    </script>
</code></pre>
</div>

 




_Reference Paper:_ https://www.nature.com/articles/nmeth.2884