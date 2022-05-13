# Sources
This page lists the main sources we used to complete our project objectives (as described on the [front page of this repository](https://github.com/thejosehuerta/GADEP#what-this-project-does)) and outlines how we used each one. <p>

## List of Sources
### Calculating Damage
To calculate the type of damage to be expected after a specific earthquake magnitude, we used: 
* [The Fragility Function Viewer](https://clip.engr.oregonstate.edu/) [🔗](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources/#the-fragility-function-viewer)
* [OHELP](https://ohelp.oregonstate.edu/)

### Shapefiles
The feature layers (points and shapes) shown on our map are shapefiles retrieved from:
* [OHELP](https://ohelp.oregonstate.edu/)
* [Geofabrik](https://download.geofabrik.de/north-america/us/oregon.html)
* [ODOT](https://www.oregon.gov/odot/Data/Pages/GIS-Data.aspx)

# The Fragility Function Viewer
[The Fragility Function Viewer](https://clip.engr.oregonstate.edu/) is a web-based user interface for the [Cascadia Lifelines Program (CLiP)](https://cascadia.oregonstate.edu/) Fragility Function Database. This database consists of fragility functions (or fragility curves) which exhibit the conditional probability of failure for a component or a system. Basically, the "fragility" can be defined as "the quality of being easily broken or damaged". <p>
Please refer to the [Official User Guide](https://clip.engr.oregonstate.edu/assets/User_manual_bgs_MSA_v1.pdf) for more information about the Fragility Function Viewer. <p>

## Fragility Database
The data contained in the Fragility Database is the foundation for our project's calculations. <p>
![image](https://user-images.githubusercontent.com/44957830/168207957-d0749c21-a3c8-4230-9f0a-4aa0c768c2e8.png) <p>
**Note:** The Fragility Database contains data from regions around the world. For the scope of this project, we only focused on the regions that contained the USA. <p>
![image](https://user-images.githubusercontent.com/44957830/168203149-d8cee617-9365-4ad4-aa9e-25deda713382.png)

## Fragility Functions
Each row in the Fragility Database is a unique fragility function. The fields and their values describe what kind of fragility function it is, and how it can be used. The following is a screenshot taken from the "[Defining Appropriate Fragility Functions for Oregon](https://app.box.com/s/vkq345sz5rvyd49k9nnjhvu907fqnkb8)" report (which is the official report for the Fragility Database) which highlights the fields that were essential to our calculations: <p>
![image](https://user-images.githubusercontent.com/44957830/168175236-f01e246a-cfd5-48b5-a941-5f60e0587901.png)

### Fragility Probabilistic Distribution
The fragility probabilistic distribution field contains the type of distribution each fragility function is. There are **four different types of fragility distribution functions** in the Fragility Database:
* Normal
* Lognormal
* Discrete
* Other

<p>

Each of these functions return an **exceedance probability (EP) value**. These values determine the probability a specific damage state has of occurring in the event of a disaster. These values can then be a part of a graph which result in a curve, hence the term "fragility curve". <p>
![image](https://user-images.githubusercontent.com/44957830/168207638-300e0638-a2f5-4f00-9bec-b183a0c2a8f2.png)



#### Normal Distribution
For our normal distribution fragility functions, the following Python function is used:
```python
# Returns a floating-point number
def normal_cdf(IM, med, std) -> float:
    return (1 + math.erf((IM - float(med)) / math.sqrt(2) / float(std))) / 2
```
This function comes from ["Probability Distributions with Python: Discrete & Continuous"](https://python.plainenglish.io/probability-distributions-with-python-discrete-continuous-1a11d7c8d717), a [Medium](https://medium.com/) post by Paul Apivat that goes over distribution functions.

#### Lognormal 
For our lognormal distribution fragility functions, the following Python function is used:
```python
# Returns a floating-point number
def lognormal_cdf(IM, med, std) -> float:
    return lognorm.cdf(IM, float(std), scale = exp(log(float(med))))
```
This function uses the lognorm function from the [scipy.stats.lognorm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.lognorm.html) Scipy API reference page.

#### Discrete

#### Other/Polynomials


#### Parameters
Furthermore, each fragility distribution function takes in the same **three parameters**:
* `IM` (Intensity Measure)
* `med` (Median)
* `std` (Standard Deviation)
