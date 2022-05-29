This page goes over the Setup Tools toolbox, its tools, and how they work.

# Setup Tools.tbx Contents
The Setup Tools toolbox contains one script tool:
* Preparation For Disaster Impact [🔗](https://github.com/thejosehuerta/GADEP/wiki/Setup-Tools-Toolbox#preparation-for-disaster-impact)

| ![image](https://user-images.githubusercontent.com/44957830/170886049-6973b0e2-db57-4c76-a72d-032d2c21d6b9.png "Setup Tools.tbx Contents") | 
|:--:| 
| ***Figure 1:*** *Setup Tools.tbx contents* |

# Preparation For Disaster Impact
The Preparation For Disaster Impact tool is a [script (or geoprocessing)](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/create-a-python-script-tool.htm) tool with one purpose: preparing [feature layers](https://pro.arcgis.com/en/pro-app/latest/help/mapping/layer-properties/feature-layers.htm) for the [Disaster Impact tool](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-impact-tool). <p>
While the interface of this tool seeks to be simple, there are actually a number of complex parts moving in the background. These parts can be split into **three** main sections:
1. Preparation [🔗](https://github.com/thejosehuerta/GADEP/wiki/Setup-Tools-Toolbox#preparation)
2. Calculations [🔗](https://github.com/thejosehuerta/GADEP/wiki/Setup-Tools-Toolbox#calculations)
3. Output [🔗](https://github.com/thejosehuerta/GADEP/wiki/Setup-Tools-Toolbox#output)

| ![image](https://user-images.githubusercontent.com/44957830/170890431-4d7eeb1e-8b29-4dcd-8fde-72a8a064bffc.png "Preparation For Disaster Impact Tool") | 
|:--:| 
| ***Figure 2:*** *Preparation For Disaster Impact tool and sections* |

## Example Scenario
The best way to understand how to use this tool is through an example. <p>
Let's say that we want to perform a damage impact analysis on bridges near the Oregon coast. We have a feature layer ready from a server we connected to that shows all bridges in Oregon.

| ![image](https://user-images.githubusercontent.com/44957830/170889933-c5b58feb-8e9a-468c-bef8-d6eb565d831e.png "Oregon Bridges") | 
|:--:| 
| ***Figure 3:*** *Bridges in Oregon* |

While the Disaster Impact tool will be the tool we use to perform our damage impact analysis, it doesn't work for just _any_ feature layer. **We'll need to use the Preparation For Disaster Impact tool to prepare the feature layer for the Disaster Impact tool**.

### Necessary Fields
In order for a feature layer to be compatible with the Disaster Impact tool, it is required to have certain fields and values. These fields and their values will be read and updated by the Disaster Impact tool, ultimately resulting in the EP and damage state values we're looking for. 

| ![image](https://user-images.githubusercontent.com/44957830/170893766-255a0b33-8836-4ed8-94c6-8b28bb632f4f.png "Necessary Fields Table") | 
|:--:| 
| ***Figure 4:*** *Necessary fields table* |

The fields shown in **Figure 4** will be the ones added to the feature layer after the tool is finished running successfully. If a field is calculated, it means the tool is capable of calculating values for it. If a field is **not** calculated, a value will not be calculated for it (i.e., the field will be created, but no values will be added). <p>

These fields and values will be added and updated throughout the tool's three main sections.

## Preparation
The first section is responsible for making sure everything is set up for the rest of the sections.

| ![image](https://user-images.githubusercontent.com/44957830/170892836-f6c97006-8be2-40f3-b422-bccd0497cd6a.png "Bridges Selected") | 
|:--:| 
| ***Figure 5:*** *Preparation section with bridges selected* |

### Input Feature
The Input Feature parameter will take in a feature layer as its parameter. As shown in **Figure 5**, this is where we'll put in the Bridges feature layer.

#### Infrastructures.gdb
The first thing that will happen is a local copy of the feature layer will be created and added to the [Infrastructures geodatabase](https://github.com/thejosehuerta/GADEP/wiki/ArcGIS-Pro-Basics#infrastructures). <p>
It's not uncommon to be working with feature layers that are hosted on a server, database, or ArcGIS Online. Subsequently, unless you are the creator of these feature layers, you normally won't have access to edit them. This includes the ability to add the fields and values we need. <p>
By creating a local copy and adding it to the Infrastructures geodatabase, we'll have our own copy that we can edit all we want, and a dedicated location for it.

#### Coordinates
The next thing that will happen is the addition of the `LONG_CALC` (longitude calculated) and `LAT_CALC` (latitude calculated) fields. <p>
The [Calculate Geometry Attributes](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/calculate-geometry-attributes.htm) tool is used to find the latitude and longitude points (in decimal degrees) for each feature in the feature layer. <p>
Some feature layers usually already contain some kind of coordinate points, however, the addition of these new fields and points ensure consistency which makes the later calculations easier.

#### Remaining Fields
 




## Calculations

## Output



