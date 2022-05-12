# Sources
This page lists the main sources we used to complete our project objectives (as described on the [front page of this repository](https://github.com/thejosehuerta/GADEP#what-this-project-does)) and describes how we used each one. <p>
## List of Sources
### Calculating Damage
To calculate the type of damage to be expected after a specific earthquake magnitude, we used: 
* [The Fragility Function Viewer](https://clip.engr.oregonstate.edu/)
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
![image](https://user-images.githubusercontent.com/44957830/168005148-f9b6e779-d320-49b8-8518-ebebfcb77d89.png) <p>
## Fragility Functions
Each row in the Fragility Database is a unique fragility function with different attributes. The following is a screenshot taken from the "[Defining Appropriate Fragility Functions for Oregon](https://app.box.com/s/vkq345sz5rvyd49k9nnjhvu907fqnkb8)" report (which is the official report for the Fragility Database) which highlights the fields that were essential to our calculations: <p>
![image](https://user-images.githubusercontent.com/44957830/168150190-3d06be32-69ac-4146-bf11-a122d56fc8bf.png)

### Fragility Probabilistic Distribution
The fragility probabilistic distribution field contains the type of distribution each fragility function is. 
#### Normal Distribution
For our normal distribution fragility functions, we used the following Python function:
```python
def normal_cdf(IM, med, std) -> float:
    return (1 + math.erf((IM - float(med)) / math.sqrt(2) / float(std))) / 2
```
This function comes from ["Probability Distributions with Python: Discrete & Continuous"](https://python.plainenglish.io/probability-distributions-with-python-discrete-continuous-1a11d7c8d717), a [Medium](https://medium.com/) post by Paul Apivat that goes over Normal as well as other distribution functions.
#### Lognormal 



