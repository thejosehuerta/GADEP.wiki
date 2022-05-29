ArcGIS Pro is a large, powerful program with a steep learning curve. This page will **not** be tutorial on how to use ArcGIS Pro, however, it will cover the basics necessary to understand and use our [tools](https://github.com/thejosehuerta/GADEP#what-this-project-does). <p>
For an actual tutorial, please visit the [official getting started page](https://pro.arcgis.com/en/pro-app/latest/get-started/introducing-arcgis-pro.htm) provided by ArcGIS Pro's development team.

# Main Sections
There are **three** main sections to ArcGIS Pro:
1. Ribbon
2. Contents pane
3. Map
4. Catalog & other panes

| ![image](https://user-images.githubusercontent.com/44957830/170358847-8bb67413-d826-423f-b9b4-bceb32fbe76d.png "ArcGIS Pro Interface") | 
|:--:| 
| ***Figure 1:*** *ArcGIS Pro interface* |

## Ribbon
ArcGIS Pro is a ribbon based program similar to Microsoft Office programs like Excel and Word. The ribbon will contain different tabs, each one containing different functions.

| ![image](https://user-images.githubusercontent.com/44957830/170332512-0939c68d-e6a5-42a8-b986-fbf331157cc6.png "Ribbon") | 
|:--:| 
| ***Figure 2:*** *Ribbon* |

## Contents Pane
The Contents pane lists the elements in the layout: maps, groups, feature layers, etc.

| ![image](https://user-images.githubusercontent.com/44957830/170187836-f711f3d4-a6f7-4ab8-a2dc-905623474d2b.png "Contents Pane") | 
|:--:| 
| ***Figure 3:*** *Contents pane* |

These items can be rearranged. Whichever one is higher in the Drawing Order will be the most visible on the map.

## Map
The Map section will contain the map that will display any icons, shapes, colors, lines, text, etc. There can be more than one map to a project, however, in this project, we are sticking to one. 

| ![image](https://user-images.githubusercontent.com/44957830/170359347-28832219-bb19-44f6-88a9-445b9fb89cac.png "ArcGIS Pro Map") | 
|:--:| 
| ***Figure 4:*** *ArcGIS Pro map with icons* |

It is also possible to change the type of map that is shown by changing the basemap. To change the basemap:
1. Click on the Map tab
2. Click on Basemap
3. Select the basemap

| ![image](https://user-images.githubusercontent.com/44957830/170360287-233bb67b-7bdc-4975-80b0-0db6b2f4d1a6.png "Change Basemap") | 
|:--:| 
| ***Figure 5:*** *Steps to change basemap* |

## Catalog & Other Panes
The Catalog pane lists items that belong to the project, such as databases, servers, toolboxes, geodatabases, folder connections, etc. <p>
This section of ArcGIS Pro is unique as it can contain multiple panes.

| ![image](https://user-images.githubusercontent.com/44957830/170188871-acc3b894-62ed-401e-97a2-05979e3e85f0.png "Catalog Pane") | ![image](https://user-images.githubusercontent.com/44957830/170188461-fe191296-9337-4ee8-9f98-e0c54489b0c6.png "Geoprocessing Pane") |
|:--:|:--:|  
| ***Figure 6:*** *Catalog pane* | ***Figure 7:*** *Geoprocessing pane* |

# GADEP Project
This project will require the use of all three sections. The most used panes will be the:
* Contents pane
* Catalog pane

## Contents Pane
The Contents pane in this project will contain two groups you can expand:
* Infrastructures
* GADEP Oregon Coast Data

| ![image](https://user-images.githubusercontent.com/44957830/170347674-a2366b9d-36ae-46ea-8b27-01c077098b21.png "Content Pane Groups") | 
|:--:| 
| ***Figure 8:*** *Contents pane groups* |

### Infrastructures
The Infrastructures group will contain the infrastructure [feature layers](https://pro.arcgis.com/en/pro-app/latest/help/mapping/layer-properties/feature-layers.htm) compatible with the [Fragility Database](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources#fragility-database). When a feature layer is compatible with the Fragility Database, it means it can be used in the [Disaster Impact tool](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-impact-tool). To know what makes a feature layer compatible, visit the [Preparation For Disaster Impact tool](https://github.com/thejosehuerta/GADEP/wiki/Setup-Tools-Toolbox#preparation-for-disaster-impact) page. <p>
Each feature layer contains a legend illustrating what color and shape to expect on the map. Each color describes what damage state the infrastructure will sustain given a specific earthquake magnitude.

| ![image](https://user-images.githubusercontent.com/44957830/170350164-f48be000-4796-4603-8c1e-462914d3f715.png "Infrastructures Legend") | 
|:--:| 
| ***Figure 9:*** *Infrastructure feature layers* |

Clicking on one of these points on the map will produce a pop-up window specifying the attributes of the point. This includes the damage state, EP value, the earthquake magnitude, and more. 

| ![image](https://user-images.githubusercontent.com/44957830/170351939-f08e62b8-6123-4526-8373-83cbf32e3644.png "Pop-up Window") | 
|:--:| 
| ***Figure 10:*** *Pop-up window* |

As of now, we only have **four** different infrastructures compatible with the Fragility Database:
* Bridges
* Electric Substations
* Water Wells
* EFSC Facilities (energy facilities under the jurisdiction of the Oregon Energy Facility Siting Council)

### GADEP Oregon Coast Data
The GADEP Oregon Coast Data group will contain the shapefiles as listed in our [Data Sources](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources/) page. <p>
Expanding each feature layer will present different icons, shapes, and colors. Each point represents the class attribute of every feature layer.

| ![image](https://user-images.githubusercontent.com/44957830/170355518-0c15352a-e76a-4c14-9cb2-11c8d39d8dea.png "ATM Class") | 
|:--:| 
| ***Figure 11:*** *Points of interest icon selected showing it's in the ATM class* | 

## Catalog Pane
In this project, we will only focus on two items in the Catalog pane:
* Toolboxes
* Databases

### Toolboxes
Toolboxes in ArcGIS Pro are containers that hold [models](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/create-a-model-tool.htm), [scripts](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/create-a-python-script-tool.htm), and toolsets (which are containers themselves that can hold other models and scripts - like a folder). <p>
Inthis project, we have **three** different toolboxes, each holding their own set of scripts:
* [GADEP.tbx](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox)
* [Other Tools.tbx](https://github.com/thejosehuerta/GADEP/wiki/Other-Tools-Toolbox)
* [Setup Tools.tbx](https://github.com/thejosehuerta/GADEP/wiki/Setup-Tools-Toolbox)

| ![image](https://user-images.githubusercontent.com/44957830/170374084-0b7ae4b0-0821-4d33-9c86-a39650509ddc.png "Toolboxes and Scripts") | 
|:--:| 
| ***Figure 12:*** *Toolboxes and their scripts* |

For more information on each toolbox and their scripts, follow the links provided.

### Databases
In ArcGIS Pro it's possible to connect to different databases and create [geodatabases](https://pro.arcgis.com/en/pro-app/latest/help/data/geodatabases/overview/what-is-a-geodatabase-.htm). <p>
In this project, we have **four** geodatabases, each with their own purpose:

| ![image](https://user-images.githubusercontent.com/44957830/170383831-690afebd-ac9b-4d25-8ff2-a3d32a2ff205.png "Geodatabases") | 
|:--:| 
| ***Figure 13:*** *Geodatabases* |

#### GADEP.gdb
The GADEP geodatabase is our default geodatabase. This is denoted by the house icon.

| ![image](https://user-images.githubusercontent.com/44957830/170384009-b2dc3cf9-ea56-4309-8da8-647a1be04b3a.png "House Icon") | 
|:--:| 
| ***Figure 14:*** *GADEP.gdb house icon* |

This geodatabase will hold our "Filtered" and "Points" [feature classes](https://pro.arcgis.com/en/pro-app/latest/help/data/geodatabases/overview/feature-class-basics.htm). 

| ![image](https://user-images.githubusercontent.com/44957830/170408866-192cff00-5441-4207-b80a-30c73a4e0bf0.png "Filtered and Points Feature Classes") | 
|:--:| 
| ***Figure 15:*** *"Filtered" and "Points" feature classes* |

Feature classes are collections of geographical features and feature layers are how these features are represented on the map, i.e., as points, lines, or polygons. <p>
In this case, these feature classes are not at anytime present on the map. Instead, the data in these feature classes are used in our calculations for the [Disaster Impact](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-impact-tool) and [Disaster Route Analysis](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-route-analysis-tool) tools. 

#### Infrastructures.gdb
The Infrastructures geodatabase will hold the feature classes for our infrastructures that are compatible with the Fragility Database.

| ![image](https://user-images.githubusercontent.com/44957830/170413854-62cf3d6f-ef6e-41b7-8172-6c7b36bd7c98.png "Infrastructures.gdb") | 
|:--:| 
| ***Figure 16:*** *Infrastructures.gdb* |

#### NetworkAnalysis.gdb
The NetworkAnalysis geodatabase will hold route analyses (if any) produced by the [Disaster Route Analysis tool](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-route-analysis-tool).

| ![image](https://user-images.githubusercontent.com/44957830/170414707-6c4425fc-66f8-433b-814a-c0dfaa95a53b.png "NetworkAnalysis.gdb") | 
|:--:| 
| ***Figure 17:*** *NetworkAnalysis.gdb* |

#### TransportationNetwork.gdb
The TransportationNetwork geodatabase will hold the OregonNetwork [feature dataset](https://pro.arcgis.com/en/pro-app/latest/help/data/feature-datasets/feature-datasets-in-arcgis-pro.htm), which will contain the OregonNetworkDataset [network dataset](https://pro.arcgis.com/en/pro-app/latest/help/analysis/networks/what-is-network-dataset-.htm). The OregonNetworkDataset is composed of the roads from [ODOT](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources/#odot), and is what allows us to perform route analyses from and to different sets of points on the map.

| ![image](https://user-images.githubusercontent.com/44957830/170415848-1ed30f0f-1204-4cb3-a8fc-08795abfcc1a.png "NetworkAnalysis.gdb") | 
|:--:| 
| ***Figure 18:*** *NetworkAnalysis.gdb* |
