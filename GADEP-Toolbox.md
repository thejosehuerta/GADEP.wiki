This page goes over the GADEP toolbox, its tools, and how they work.

# GADEP.tbx Contents
The GADEP toolbox contains two script tools:
* Disaster Impact
* Disaster Route Analysis

| ![image](https://user-images.githubusercontent.com/44957830/170425412-4fc92023-f97d-484f-a68e-42780f3b0b66.png "GADEP.tbx Contents") | 
|:--:| 
| ***Figure 1:*** *GADEP.tbx contents* |

## Disaster Impact Tool
The Disaster Impact tool is a [script (or geoprocessing)](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/create-a-python-script-tool.htm) tool capable of calculating the disaster impact on one or multiple infrastructures given an earthquake magnitude.

| ![image](https://user-images.githubusercontent.com/44957830/170425488-a289a613-cbf4-440a-9c69-f7446fc7ab74.png "Disaster Impact Tool") | 
|:--:| 
| ***Figure 2:*** *Disaster Impact tool* |

## Parameters
This tool takes in **two** different parameters:
* Feature Layer
* Earthquake Magnitude

### Feature Layer
The Feature Layer parameter will take in one or multiple different feature classes present **only** in the [Infrastructures geodatabase](https://github.com/thejosehuerta/GADEP/wiki/ArcGIS-Pro-Basics#infrastructuresgdb). Feature classes in this geodatabase are compatible with the [Fragility Database](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources#fragility-database), meaning they will already contain the fields and values necessary to be used in this tool. Learn more about what makes a feature class compatible with the Fragility Database and this tool in the [Preparation For Disaster Impact tool]() page. <p>
This parameter will contain two different dropdown arrows to select the infrastructures you want to use in this tool.

| ![image](https://user-images.githubusercontent.com/44957830/170428161-e84e3485-66e3-43bb-ba6a-1ffa70a7077a.png "Dropdown Arrows") | 
|:--:| 
| ***Figure 3:*** *Feature Layer dropdown arrows* |

To select one or multiple infrastructures:
1. Click on one of the dropdowns (**preferably the top one; it allows multi-select**)
2. Make your selection(s) (or select the Toggle All Checkboxes option to select all)
3. Click Add

| ![image](https://user-images.githubusercontent.com/44957830/170429911-5b44626e-b030-4d01-9c3a-cc940d1e52e5.png "Selecting Feature Classes") | 
|:--:| 
| ***Figure 4:*** *Selecting feature classes* |

The infrastructure feature classes will be added to the tool as a list. 

| ![image](https://user-images.githubusercontent.com/44957830/170430716-1cc79076-7f8b-4cbb-944c-824d59906f31.png "Selected Infrastructures") | 
|:--:| 
| ***Figure 5:*** *Selected Infrastructures* |

## Disaster Route Analysis Tool
The