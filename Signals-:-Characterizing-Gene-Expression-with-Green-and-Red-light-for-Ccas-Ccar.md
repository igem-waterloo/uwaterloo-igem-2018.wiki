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

 


<html>
<head>
<pre><code>

<script src="https://cdn.plot.ly/plotly-latest.min.js">
</script>
</head>
<body>
<div id="plotly-div"></div>
<script>
trace1 = {
z: [['GFP DATA', 'GFP DATA'], ['113.238', '16.0113'], ['118.685', '15.9713'], ['105.597', '16.1691'], ['101.377', '16.2906'], ['97.4629', '16.5317'], ['101.323', '17.3994'], ['84.4539', '18.4481'], ['80.0233', '19.2064'], ['66.8584', '20.4354'], ['64.3583', '21.0322'], ['70.8595', '21.9576'], ['62.7989', '23.1646'], ['49.8392', '23.6339'], ['54.2701', '25.7381'], ['55.1672', '27.1041'], ['62.1228', '31.7533'], ['55.8229', '29.8469'], ['49.9762', '31.8235'], ['41.7626', '34.2026'], ['52.3776', '34.4913'], ['44.3458', '37.74'], ['45.0397', '40.3569'], ['37.9353', '43.8127'], ['31.9948', '42.9836'], ['40.374', '50.3686'], ['35.8856', '47.7426'], ['35.4469', '49.6007'], ['46.9175', '49.9193'], ['31.4467', '55.4726'], ['31.6863', '52.1985'], ['42.7486', '52.4397'], ['34.2571', '56.1795'], ['36.2867', '59.6928'], ['42.2501', '60.8696'], ['38.7238', '58.9832'], ['29.9129', '61.3951'], ['36.8612', '60.9935'], ['30.0496', '60.287'], ['39.9703', '59.8394'], ['32.4226', '61.6345'], ['32.2949', '63.4484'], ['30.9858', '62.8259'], ['29.4742', '63.0807'], ['31.4006', '65.812'], ['27.4804', '63.0812'], ['29.0489', '62.6367'], ['27.4487', '65.2519'], ['27.3833', '63.768'], ['30.4859', '64.2552'], ['32.1078', '65.7292'], ['28.3163', '66.9371'], ['22.0758', '71.4852'], ['22.5058', '73.3016'], ['22.5346', '74.5057'], ['21.8476', '74.7819'], ['20.3753', '75.2408'], ['21.4597', '75.0986'], ['18.6995', '75.1291'], ['19.2647', '75.2127'], ['20.4056', '75.6247'], ['22.3543', '76.3943'], ['21.5223', '76.1839'], ['21.6854', '76.842'], ['17.3245', '77.4978']], 
cauto: true, 
cmax: 118.685, 
cmin: 15.9713, 
type: 'surface', 
uid: '01bd95', 
zsrc: 'Shreya_ubilab:40:fd3adf,5e9e40'
};
data = [trace1];
layout = {
hovermode: 'closest', 
scene: {
aspectmode: 'auto', 
aspectratio: {
x: 1, 
y: 1, 
z: 1
}, 
camera: {
center: {
x: 0, 
y: 0, 
z: 0
}, 
eye: {
x: -1.85238445339, 
y: 0.3590647512, 
z: -0.00143553776706
}, 
up: {
x: 0, 
y: 0, 
z: 1
}
}
}, 
xaxis: {title: 'Column 0'}, 
yaxis: {title: 'Column 3'}
};
Plotly.plot('plotly-div', {
data: data,
layout: layout
});
</script>
</body>
</html>      


***

<iframe width="900" height="800" frameborder="0" scrolling="no" src="//plot.ly/~Shreya_ubilab/48.embed"></iframe>


_Reference Paper:_ https://www.nature.com/articles/nmeth.2884