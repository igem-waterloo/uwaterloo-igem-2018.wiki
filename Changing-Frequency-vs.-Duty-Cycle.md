# Setting the Frequency and Duty Cycle for Light Modulation

To alter gene expression of the optogenetic system, the modulation of light can be used to provide different degrees of gene expression.  In turn, the modulation of light can be affected by changing the either the frequency or period of modulation, or the duty cycle.  However, changing the frequency or period, or changing the duty cycle will have effects on observed gene expression.<sup>1</sup>  For the purposes of our system, it was decided to alter the duty cycle and keep the frequency constant.

Previous studies using the same optogenetic system expressing GFP and controlled using pulse-width modulation (PWM) demonstrated that frequency largely plays are role in modifying the amplitude of gene expression (difference between the maximal and minimal fluorescence values).  Where a longer period indicated a larger amplitude.<sup>1</sup>  This means that changing the period of light modulation affected variability of gene expression observed between light pulses.  Since the goal of the project is a fine-tuned controller for growth rate, it would be more beneficial to use a shorter and fixed period to minimize variability of expression of the optogenetic system.

To determine what fixed period to use, certain boundaries must be kept in mind.  First, the implementation of a PWM control strategy require that switching between ‘on’ and ‘off’ light signals occurs more rapidly than the system can respond.<sup>1</sup>  This allows the system to average the input and return an even output, despite light modulation.  Secondly, at low input period, the system cannot respond fast enough to track input signals for induction and repression, which is required for PWM control.<sup>1</sup>  To remain within these boundaries, previous research indicates using a period in the range of 1-10 minutes.<sup>1</sup>  

Thus, to vary the amount of light being delivered to the system to provide a continuous rate of gene expression, the duty cycle must be varied.  The duty cycle, in our case, is defined as the percentage ratio of time the light is on to time the light is off.<sup>1</sup>  For example, if the period is 100 seconds and the light is on for 75 seconds.  The duty cycle would be 75%.  Intuitively, a longer period indicates a greater amount of observed gene expression and vice versa.<sup>1</sup>  Thus, by adjusting the duty cycle, different levels of gene expression can be observed.

#### Summary:
* Decided to use a fixed period in the range of 1-10 minutes to minimize variability of expression of the optogenetic system controlled with pulse-width modulation.
* Will adjust the duty cycle of PWM to affect levels of gene expression of the optogenetic system.

#### References:
**1.** Davidson, E. A., Basu, A. S., & Bayer, T. S. (2013). Programming     Microbes Using Pulse Width Modulation of Optical Signals. *Journal of Molecular Biology*, 425(22), 4161–4166. doi:10.1016/j.jmb.2013.07.036
