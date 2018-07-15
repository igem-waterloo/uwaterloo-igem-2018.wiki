Methionine(Met) is a unique sulphur containing amino acid that is found in many protiens. 
MetE is an enzyme that helps in making methionine. Methionine then helps in making bio-mass. 

MetE -> Methionine -> Bio-mass

MetE is a large and slow enzyme, whose production consumes ∼8% of the total protein synthesis capacity in media devoid of Met.

                  Does the cost of increasing MetE production further out weight its benefits? 
 
* The benefit of producing MetE arises from the observation that it is a bottleneck for the Met supply for protein synthesis. Hence, devoting more protein synthesis capacity to MetE increases growth rate linearly.

* The cost of producing excess proteins, independent of their function, comes from competition for ribosomes—an effect that has been widely studied for E. coli.  As a result of decreased amount of ribosomes that are necessary for auto-catalysis, growth rate decreases.

It has been experimentally verified that both increase and deacrease of MetE production leads to slower growth. Therefore, the expression of the key enzyme MetE is accurately tuned to allow for the highest possible growth rate. 
The cost of expressing MetE is the main determinant factor for slower growth _when Methionine (Met) is limiting._ 

To understand why cells produce the measure level of MetE when it is limiting methionine and protien synthesis, the growth rate is modeled as a function of the amount of MetE synthesized. The model takes into account the cost and benefit of MetE seperately. 

### Model to predict optimal level of MetE and growth rate

**Cost Function**
* λ : Growth rate  as a function of the mass fraction of MetE in the proteome (ϕE): 
* λ0 = 1.93 hr−1 is the growth rate in methionine-supplemented media
* ϕC = 0.48 is the phenomenological parameter 
* ϕm/c = 0.045 is the mass fraction of all enzymes except MetE in the methionine and cysteine biosynthesis pathways
 
ϕm/c is fixed and ϕE is varied because these other enzymes appear to be made in excess capacity. 
This cost function is plotted in red.

->Eqn to be added 



![Plot](https://ars.els-cdn.com/content/image/1-s2.0-S0092867414002323-gr7.jpg)
                                       

_((B) Model predicting the optimal MetE level. In a model that considers the cost and benefit of MetE expression, the maximal growth rate is plotted as a function of the mass fraction of MetE in the proteome. The cost due to competition with new ribosome synthesis is shown in red, and the benefit from increased Met flux is shown in blue. The maximal growth rate is highest (28 min) when the mass fraction of MetE is ∼7%. This prediction agrees with experimental results.)_

**Benefit Function**
The benefit function is based on our observation that the rate of Met synthesis at maximal MetE activity is equal to the rate of Met consumption by protein synthesis:
* NE, NR are the numbers of MetE and translating ribosomes, respectively. 
* kcat, ke are the turnover number of MetE and translation elongation rate, respectively. 
* fmet is the fraction of translated codons that encodes methionine. 

->Eqn to be added 


_These two constraints predict that the fastest growth rate, a 28 min doubling time, is achieved at an optimal MetE level of 7% of protein synthesis capacity_

Reference Paper:_ https://www.sciencedirect.com/science/article/pii/S0092867414002323_