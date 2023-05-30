# INITIALIZATION FUNCION

Firstly, it is necessary to create the main function of our code
To start with, it is necessary (as we are working with jupyter and with an object-oriented programming) to import two popular libraries: Numpy and Matplotlib.

***


 **import numpy as np**
 **import matlolib.pyplot as plt**


***

By importing these libraries, we gain access to their functions and capabilities, which we are going to use to perform various numerical computations and create visualizations or plots of your data.

Then, we are going to create a class named Individual corresponding to a genetic algorithm with two attributes: "ngenes"= number of genes, and "genotype".
We set the number of genes attribute with an int variable, and the genotype attribute as a NumPy array.


***


**class Individual:
    def __init__(self, ngenes = None, genotype = None):
        self.ngenes = int(ngenes)
        self.genotype = np.array(genotype)**

***

Once the main idea is stablished, we are going to define a method to set a binary genotype randomly to each individual with probability 0.5 assign a value of 1 or 0 to each gene found in the genotype.


***

**def set_random_genotype(self):
        self.genotype = np.random.binomial(1, 0.5, size=self.ngenes)**

***

In order of this method to run correctly, we need to define a seed and create a population as the following code shows.


***
**# define the seed**
**np.random.seed(123)**

**# creating 1000 individuals**
**numind = 1000**
**pob = [Individual1(ngenes=4) for _ in range(numind)]**

***

Finally, we are going to create another function to generate random genotypes with continuous values that are limited to some specific bounds previously established.

We need to highlight that to process this last step, the initialization suffers some changes regarding to the upper and lower bounds as shown in the following lines.


***
**class Individual2:**
    **def __init__(self, ngenes=10, limabajo=None, limarriba=None, genotype=None):**
        **self.ngenes = int(ngenes)**
        **if limabajo is None:**
            **limabajo = [0]*self.ngenes**
        **if limarriba is None:**
            **limarriba = [1]*self.ngenes**
        **self.limabajo = np.array(limabajo)**
        **self.limarriba = np.array(limarriba)**
        **if genotype is None:**
            **self.genotype = np.zeros(self.ngenes)**
            **self.set_random_genotype()**
        **else:**
            **self.genotype = np.array(genotype)**

***
