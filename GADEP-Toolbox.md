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

The feature classes will be added to the parameter as a list. 

| ![image](https://user-images.githubusercontent.com/44957830/170430716-1cc79076-7f8b-4cbb-944c-824d59906f31.png "Selected Infrastructures") | 
|:--:| 
| ***Figure 5:*** *Selected Infrastructures* |

### Earthquake Magnitude
The Earthquake Magnitude parameter has a dropdown arrow which will reveal **four** different options:

| ![image](https://user-images.githubusercontent.com/44957830/170762682-f9f74f04-9cd2-4de2-8f5a-0506273d4ddd.png "Earthquake Magnitude")  | 
|:--:| 
| ***Figure 6:*** *Earthquake Magnitude parameter* |

Every earthquake magnitude produces different data and variables that are going to be used in our calculations. For this project, our data was limited to these four magnitudes. <p>
Make your selection by clicking on it.

| ![image](https://user-images.githubusercontent.com/44957830/170767766-088cfbcf-0b4a-4b07-99ff-690045a7d431.png "Earthquake Magnitude Selection") | 
|:--:| 
| ***Figure 7:*** *Earthquake Magnitude selection* | 

## Running The Tool
To run the tool, click on the Run button.

| ![image](https://user-images.githubusercontent.com/44957830/170768635-32f953fa-e3f3-4373-b7b5-af375f9d6f8f.png "Run Button") | 
|:--:| 
| ***Figure 8:*** *Run button* |

### View Details
When the tool is running, click on View Details to view the tool's progress.

| ![image](https://user-images.githubusercontent.com/44957830/170773360-735ac35a-9e0f-43fc-864d-150a7b501d06.png "Tool Running") | ![image](https://user-images.githubusercontent.com/44957830/170772411-3b414744-cf5f-4e0a-940e-a3d8daedec87.png "Messages") |
|:--:|:--:|
| ***Figure 9:*** *Tool running* | ***Figure 10:*** *View Details messages* |

As the tool runs, messages are printed out as significant sections in the code are reached. In this case, we can see the messages in **Figure 10** stating that the simulation for each infrastructure was successful (meaning that the calculations were performed successfully).

## Results
To see the results of the calculations on the map, we can click on the refresh button located on the lower right side of the map.

| ![image](https://user-images.githubusercontent.com/44957830/170776539-be03be23-7fd4-4b95-95dc-cbf55d959130.png "Refresh Button") | 
|:--:| 
| ***Figure 11:*** *Refresh button* |

The infrastructures we chose in our Feature Layer parameter will update their colors according to their Damage legend.

| ![image](https://user-images.githubusercontent.com/44957830/170776839-9fed70ab-86aa-4dd9-966f-bc6071b8f048.png "Bridges Damage Legend") | ![image](https://user-images.githubusercontent.com/44957830/170777041-a5e91986-689c-4443-b761-6f4cfc954f7d.png "Bridges Damage") |
|:--:|:--|
| ***Figure 12:*** *Damage legend for bridges* | ***Figure 13:*** *Bridges damage results* |

Clicking on one of these points will produce a pop-up window describing its attributes, including the damage state, the EP value, and the earthquake magnitude selected.

| ![image](https://user-images.githubusercontent.com/44957830/170786174-be0b2b57-4bba-4985-b5ea-c07bc8e843b4.png "Bridge Pop-Up") | 
|:--:| 
| ***Figure 14:*** *Bridge pop-up* |

These values will be updated for every infrastructure selected in the Feature Layer parameter. <p>
As a result, we have a tool capable of knowing what kind of damage to expect on specific infrastructures after an earthquake. 

## Disaster Route Analysis Tool
The Disaster Route Analysis tool is a [script (or geoprocessing)](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/create-a-python-script-tool.htm) tool capable of finding optimal routes between two different sets of points while avoiding any bridges that are too badly damaged. 

| ![image](https://user-images.githubusercontent.com/44957830/170790870-8fc0250f-07dc-4b39-a50e-b267f622b12b.png "Disaster Route Analysis Tool") | 
|:--:| 
| ***Figure 15:*** *Disaster Route Analysis tool* |

## Parameters
This tool takes in **two** different parameters:
* Feature Layer
* Earthquake Magnitude

### Feature Layer

### View Details
When the tool is running, click on View Details to view the tool's progress.

| ![image](https://user-images.githubusercontent.com/44957830/170773360-735ac35a-9e0f-43fc-864d-150a7b501d06.png "Tool Running") | ![image](https://user-images.githubusercontent.com/44957830/170772411-3b414744-cf5f-4e0a-940e-a3d8daedec87.png "Messages") |
|:--:|:--:|
| ***Figure 9:*** *Tool running* | ***Figure 10:*** *View Details messages* |

As the tool runs, messages are printed out as significant sections in the code are reached. In this case, ure 10** stating that the simulation for each infrastructure was successful (meaning that the calculations were performed successfully).

## Results
