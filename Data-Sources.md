# Sources
This page lists the main sources we used to complete our project objectives (as described on the [front page of this repository](https://github.com/thejosehuerta/GADEP#what-this-project-does)) and outlines how we used each one. <p>

## List of Sources
### Calculations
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
The data contained in the Fragility Database is the foundation for our project's calculations. 
To view this data in a csv or Excel format, find it in our [Fragility Database Google Drive folder](https://drive.google.com/drive/folders/1Y6QlVzwulOj9FQoYz813MgzWl5Nnzzhf?usp=sharing). <p>
| ![image](https://user-images.githubusercontent.com/44957830/168207957-d0749c21-a3c8-4230-9f0a-4aa0c768c2e8.png "The Fragility Database") | 
|:--:| 
| ***Figure 1:*** *The Fragility Database* |

**Note:** The Fragility Database contains data from regions around the world. For the scope of this project, we only focused on the regions that contained the USA. 

## Fragility Functions
Each row in the Fragility Database is a unique fragility function. The fields and their values describe what kind of fragility function it is, and how it can be used. The following is a screenshot taken from "[Defining Appropriate Fragility Functions for Oregon](https://app.box.com/s/vkq345sz5rvyd49k9nnjhvu907fqnkb8)", the official report for the Fragility Database, which highlights the fields that were essential to our calculations:
| ![image](https://user-images.githubusercontent.com/44957830/168175236-f01e246a-cfd5-48b5-a941-5f60e0587901.png "Fragility Database Fields") | 
|:--:| 
| ***Figure 2:*** *Fragility Database fields* |

### Fragility Probabilistic Distribution
The fragility probabilistic distribution field contains the type of probability distribution each fragility function is. A probability distribution is a mathematical function that gives the probabilities of occurrence of different possible outcomes for an experiment<sup>[1](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources#references)</sup>. In our case, the experiment is a disaster event, i.e., an earthquake, and the outcomes are the possible damage states an infrastructure will sustain, i.e., its fragility. <p>
There are **four different types of fragility probabilistic distribution functions** in the Fragility Database:
* Normal
* Lognormal
* Discrete
* Other

<p>

These functions return an **exceedance probability (EP) value**. These values determine the probability a specific damage state has of occurring in the event of a disaster. These values can then be a part of a graph which result in a curve, hence the term "fragility curve".
| ![image](https://user-images.githubusercontent.com/44957830/168207638-300e0638-a2f5-4f00-9bec-b183a0c2a8f2.png "Lognormal Curve") | 
|:--:| 
| ***Figure 3:*** *Lognormal fragility curve graph for damage states slight, moderate, extensive, and complete* |

#### Normal
For our normal fragility probabilistic distribution functions, the following Python function is used:
```python
# Returns a floating-point number
def normal_cdf(IM, med, std) -> float:
    return (1 + math.erf((IM - float(med)) / math.sqrt(2) / float(std))) / 2
```
This function comes from ["Probability Distributions with Python: Discrete & Continuous"](https://python.plainenglish.io/probability-distributions-with-python-discrete-continuous-1a11d7c8d717), a [Medium](https://medium.com/) post by Paul Apivat that goes over distribution functions.

#### Lognormal 
For our lognormal fragility probabilistic distribution functions, the following Python function is used:
```python
# Returns a floating-point number
def lognormal_cdf(IM, med, std) -> float:
    return lognorm.cdf(IM, float(std), scale = exp(log(float(med))))
```
This function uses the `lognorm` function from the [scipy.stats.lognorm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.lognorm.html) Scipy API reference page.

#### Discrete
For our discrete fragility probabilistic distribution functions, the following Python function is used:
```python
# Returns a floating-point number
def discrete(IM, med, std) -> float:
    # First, convert med and std to individual arrays containing floats
    x = [float(num) for num in med.split()]
    y = [float(num) for num in std.split()]

    # If the IM value we choose is less than the first element in the x array (which should be the smallest one by default),
    # then linear interpolation will fail. 
    # We can get around this by defaulting the IM value to that first element. 
    if IM < x[0]:
        IM = x[0]

    # Use interpolate function to take in float arrays and develop a function.
    # The fill_value is set to “extrapolate”, which means we can calculate points outside the data range.
    linearInterpolation = interpolate.interp1d(x, y, fill_value='extrapolate')

    # Utilize this interpolation function with the IM as an argument to calculate and return the EP value 
    return linearInterpolation(IM)
```
For discrete fragility probabilistic distribution functions in the Fragility Database, the `med` and `std` parameters will be strings consisting of different values increasing linearly, e.g.: <p>
```python
med = "0.15 0.25 0.35 0.45 0.55 0.65 0.75 0.85 0.95 1.05 1.25"
std = "0.083 0.125 0.177 0.266 0.369 0.479 0.599 0.698 0.786 0.864 0.937"
```
As opposed to our normal and lognormal functions, **our EP values are already known** for our discrete fragility functions. They are the values in the `std` parameter. As for the `med` parameter, it will contain the known `IM` values. Both these parameters will contain the same number of values and increase linearly. Placing these values on a graph with the `std` EP values on the Y-axis and the `med` IM values on the X-axis, we get our fragility curve.
| ![image](https://user-images.githubusercontent.com/44957830/168725902-f32053d1-2034-412d-ab00-7f450c38fd84.png "Discrete Curve") | 
|:--:| 
| ***Figure 4:*** *Discrete fragility curve graph for damage state minor, and a point selected* |

However, what if we want to calculate an EP value with an IM value that is not in either of these parameters? In this case, the `interpolate.interp1d` function from the [scipy.interpolate.interp1d](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.interp1d.html) Scipy API reference page lets us calculate the EP values we don't know using linear interpolation. 

#### Other
For our other fragility probabilistic distribution functions, the following Python function is used:
```python
def polynomial(IM, polynomial, IMDesc, D = 1) -> float:
    # Cast D parameter to string and wrap it in parentheses.
    # Some formulas use log, therefore, we want to make sure the D parameter is wrapped in parentheses.
    D = "(" + str(D) + ")"

    # Store the new string with the updated IM value in a temporary variable
    temp = str(polynomial).replace(IMDesc, str(IM)).replace("D", D).replace("^", "**")
    # Evaluate and return the calculated value.
    return eval(temp) 
```
In the Fragility Database, any fragility function that is not normal, lognormal, or discrete, is a **polynomial function**. These functions already exist in the Fragility Database as strings under the `Fragility_polynomial` field.
| ![image](https://user-images.githubusercontent.com/44957830/168729996-9055f825-eeaa-4325-ad33-38a065b70062.png "Fragility_polynomial field") | 
|:--:| 
| ***Figure 5:*** *Fragility_polynomial field* |

Polynomial fragility functions were **unused** in the scope of this project due to the fact that they **only applied to buried pipelines** and we didn't have any shapefiles for them. However, the Python function is set up to work in the event they are added to this project. <p>

Basically, We take the polynomial value (which is a string) as a parameter. It will have one or both of the following:
* IM Description (e.g., `PGA`, `PGV`, etc.)
* `D` (Buried pipeline diameter)

What we do is, using the `.replace` function, replace these variables with the actual values we want to plug into the polynomial. Then, we use the `eval` function to evaluate this string as Python code and then we get the value we want. <p>
Polynomial functions will **not return an EP value**. Instead, the value returned will be a **repair rate**. These are located in the `Fragility_description` field and there will be two different kinds:
* Repairs/1000ft
* Repairs/Km

| ![image](https://user-images.githubusercontent.com/44957830/168885692-3be9749f-b9af-44c8-82e6-871ae0510120.png "Polynomial Line") | 
|:--:| 
| ***Figure 6:*** *Polynomial line graph showing Repairs/1000ft repair rate* |

### Parameters
Each fragility probabilistic distribution functions takes in one or all of the following **three parameters**:
* `IM` (Intensity Measure)
* `med` (Median)
* `std` (Standard Deviation)

#### IM (Intensity Measure)
In the Fragility Database, there are **six different intensity measures**:
* PGA (Peak Ground Acceleration)
* PGD (Peak Ground Displacement)
* PGV (Peak Ground Velocity)
* Return Period
* Sa (Spectral Acceleration)
* Wind Speed

While our Python functions are set up to accept any intensity measure value, for the scope of this project, **we only had access to PGA values**. 

#### PGA (Peak Ground Acceleration)
During an earthquake, the ground shakes and experiences acceleration. This acceleration is not a measure of the total energy (magnitude, or size) of an earthquake, but rather of how hard the earth shakes at a given geographic point. Thus, peak ground acceleration is the maximum ground acceleration at these points<sup>[2](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources#references)</sup>. <p>
To get access to the PGA values in Oregon, [OHELP](https://ohelp.oregonstate.edu/) provides four different [soil maps](https://en.wikipedia.org/wiki/Soil_map), each one for a specific earthquake magnitude.

| ![image](https://user-images.githubusercontent.com/44957830/169162501-4de73254-75f2-476f-81e2-689a59c934c7.png "CSZ Multi-Scenario PGA Option") | ![image](https://user-images.githubusercontent.com/44957830/169162789-bfdacb29-1347-481f-bc32-26e72e36b323.png "8.1 Magnitude Soil Map")|
|:--:|:--:|
| ***Figure 7:*** *OHELP PGA Option* | ***Figure 8:*** *2D 8.1 earthquake magnitude soil map*|

As seen in **Figure 8**, each soil map will have a legend that illustrates what PGA values to expect in a specific region on the map. 

#### Median & Standard Deviation
The median is a measure of central tendency that gives an indication of the average value of a distribution of figures. Standard deviation is a widely used measurement of variability used in statistics that shows how much variation there is from the average<sup>[3](https://assessment.tki.org.nz/Using-evidence-for-learning/Working-with-data/Concepts/Mean-median-and-standard-deviation)</sup>.


***
# References
1. [Probability distribution](https://en.wikipedia.org/wiki/Probability_distribution#cite_note-:1-3)
2. [Peak ground acceleration](https://en.wikipedia.org/wiki/Peak_ground_acceleration)
3. [Mean, median, and standard deviation](https://assessment.tki.org.nz/Using-evidence-for-learning/Working-with-data/Concepts/Mean-median-and-standard-deviation)
