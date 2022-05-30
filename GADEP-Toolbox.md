This page goes over the GADEP toolbox, its tools, and how they work.

# GADEP.tbx Contents
The GADEP toolbox contains two script tools:
* Disaster Impact [🔗](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-impact-tool)
* Disaster Route Analysis [🔗](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-route-analysis-tool)

| ![image](https://user-images.githubusercontent.com/44957830/170425412-4fc92023-f97d-484f-a68e-42780f3b0b66.png "GADEP.tbx Contents") | 
|:--:| 
| ***Figure 1:*** *GADEP.tbx contents* |

# Disaster Impact Tool
The Disaster Impact tool is a [script (or geoprocessing)](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/create-a-python-script-tool.htm) tool capable of calculating the disaster impact on one or multiple infrastructures given an earthquake magnitude.

| ![image](https://user-images.githubusercontent.com/44957830/170425488-a289a613-cbf4-440a-9c69-f7446fc7ab74.png "Disaster Impact Tool") | 
|:--:| 
| ***Figure 2:*** *Disaster Impact tool* |

## Parameters
This tool takes in **two** different parameters:
* Feature Layer
* Earthquake Magnitude

### Feature Layer
The Feature Layer parameter will take in one or multiple different feature classes present **only** in the [Infrastructures geodatabase](https://github.com/thejosehuerta/GADEP/wiki/ArcGIS-Pro-Basics#infrastructuresgdb). Feature classes in this geodatabase are compatible with the [Fragility Database](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources#fragility-database), meaning they will already contain the fields and values necessary to be used in this tool. Learn more about what makes a feature class compatible with the Fragility Database and this tool in the [Preparation For Disaster Impact tool](https://github.com/thejosehuerta/GADEP/wiki/Setup-Tools-Toolbox#preparation-for-disaster-impact) page. <p>
This parameter will contain two different dropdown arrows to select the infrastructures.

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

Every earthquake magnitude produces different data and variables. For this project, our data was limited to these four magnitudes. <p>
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

| ![image](https://user-images.githubusercontent.com/44957830/170807868-4fd2ccfa-7596-462f-acff-db841f1e990b.png "Refresh Button") | 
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
From **Figure 14**, we can see that, in an earthquake magnitude of 9.0, we can expect this specific bridge to have a 99% probability of being slightly damaged. <p>
As a result, we know what kind of damage to expect on specific infrastructures after an earthquake. 

# Disaster Route Analysis Tool
The Disaster Route Analysis tool is a [script (or geoprocessing)](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/create-a-python-script-tool.htm) tool capable of finding optimal routes between two different sets of points while avoiding any bridges that are too badly damaged. <p>
This tool can be split into three sections:
1. Disaster Impact Tool [🔗](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-impact-tool-1)
2. Starting & and end points [🔗](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#starting--end-points)
3. Route Analysis [🔗](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#route-analysis)

| ![image](https://user-images.githubusercontent.com/44957830/170808652-1007e488-9c00-4c98-b4b5-33d795c42530.png "Disaster Route Analysis Tool") | 
|:--:| 
| ***Figure 15:*** *Disaster Route Analysis tool and sections* |

## Example Scenario
The best way to understand how to use this tool is through an example. <p>
Let's say that we want to find the safest routes from **hotels** in Clatsop county, Oregon to the nearest **fire stations**.

| ![image](https://user-images.githubusercontent.com/44957830/170809517-51e3e4d5-c7c7-454b-8990-6a46dc1831fa.png "Routing Scenario") | 
|:--:| 
| ***Figure 16:*** *Routing scenario* |

In **Figure 16**, the icons circled in **yellow** are the **hotels**. The nearest **fire station** is circled in **green**, and the **bridges** we must either avoid or cross are circled in **red**.

## Disaster Impact Tool
The first section is the Disaster Impact Tool section.

| ![image](https://user-images.githubusercontent.com/44957830/170808320-d5518986-e9de-4f04-93ba-1db6ff218abe.png "Disaster Impact Tool Section") | 
|:--:| 
| ***Figure 17:*** *Disaster Impact tool section* |

### Run Disaster Impact Tool
The first parameter for this tool is the Run Disaster Impact Tool checkmark box. This checkmark box is **checked by default**. It ensures that the Disaster Impact tool will be ran. <p>
If you are running multiple routing scenarios back to back with the same earthquake magnitude, running the Disaster Impact tool will return the same values over and over again. Therefore, that is why it's an option in this tool.

### Earthquake Magnitude
Exactly like the [Earthquake Magnitude](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#earthquake-magnitude) parameter in the [Disaster Impact tool](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-impact-tool), the Earthquake Magnitude parameter for this tool has a dropdown containing different earthquake magnitudes to choose from.

In this example, we want to see how an **earthquake magnitude of 9.0** is going to impact our routes from hotels to fire stations. 

| ![image](https://user-images.githubusercontent.com/44957830/170810159-1fca5d3b-ce1b-4a97-801f-65307c6b3c24.png "Earthquake magnitude of 9.0") | 
|:--:| 
| ***Figure 18:*** *Earthquake magnitude of 9.0 chosen* |

## Starting & End Points
The second section is where we'll put our starting and end points. 

| ![image](https://user-images.githubusercontent.com/44957830/170811136-cf7cd96e-b08e-4858-a8f9-8b9ff66775fd.png "Starting & End Points Section") | 
|:--:| 
| ***Figure 19:*** *Starting and end points section* |   

### Starting Points (Incidents)
The starting points (also known as incidents) parameter will accept a [feature layer](https://pro.arcgis.com/en/pro-app/latest/help/mapping/layer-properties/feature-layers.htm) as its value. <p>
For this project, any feature layer located in our [GADEP Oregon Coast Data](https://github.com/thejosehuerta/GADEP/wiki/ArcGIS-Pro-Basics#gadep-oregon-coast-data) group can be used. 

| ![image](https://user-images.githubusercontent.com/44957830/170811698-b5e1461f-93d2-4394-a9e9-0aaa7d58d2b6.png "GADEP Oregon Coast Data Group") | 
|:--:| 
| ***Figure 20:*** *GADEP Oregon Coast Data group* |

In this case, both the **hotels** and **fire stations** belong to the **Points of Interest** feature layer. Therefore, this will be our selection for this parameter.

| ![image](https://user-images.githubusercontent.com/44957830/170811745-224dd92f-87f0-4e2b-be5e-9d2ff41058b9.png "Points of Interest Selected") | 
|:--:| 
| ***Figure 21:*** *Points of Interest selected* |

### Incidents Filter
To actually select the hotels as our starting points, we need to filter the Points of Interest feature layer. <p>
Clicking on one of the hotels, we can see that it belongs to the "hotel" class.

| ![image](https://user-images.githubusercontent.com/44957830/170813275-7cb921b6-def0-437d-8b6f-3b4006438a36.png "Hotel Class Attribute") | 
|:--:| 
| ***Figure 22:*** *Hotel class attribute* |

Thus, we can use the Incidents Filter SQL expression builder to add this as a filter.

| ![image](https://user-images.githubusercontent.com/44957830/170812103-29a40808-33d9-4c26-ae5e-a6d3790994c7.png "Hotel Class Filter") | 
|:--:| 
| ***Figure 23:*** *Hotel class filter* |

To filter this even further, we can also select the county of the hotels we're interested in. In this case we'll select Clatsop county.

| ![image](https://user-images.githubusercontent.com/44957830/170812373-b19b9467-c711-4149-812c-7b9bf3f7d227.png "Clatsop County Filter") | 
|:--:| 
| ***Figure 24:*** *Clatsop county filter* |

Moreover, the dropdown in the middle represents the relationship between the fields and values we're interested in.

| ![image](https://user-images.githubusercontent.com/44957830/170812462-1ce94848-841a-463c-8ff4-fa7595c90972.png "SQL Expression Middle Dropdown") | 
|:--:| 
| ***Figure 25:*** *SQL expression middle dropdown* |

If you instead wanted to work with hotels **not** in Clatsop county, you would define this from the dropdown. 

### End Points (Facilities)
Exactly like the [Starting Points](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox/#starting-points-incidents) parameter, the End Points (also known as facilities) parameter will accept a feature layer as its parameter, and any feature layer located in our [GADEP Oregon Coast Data](https://github.com/thejosehuerta/GADEP/wiki/ArcGIS-Pro-Basics#gadep-oregon-coast-data) group can be used. <p>
We will repeat the steps from the Starting Points parameter and select the Points of Interest feature layer as our parameter.

| ![image](https://user-images.githubusercontent.com/44957830/170812734-0179aa32-90c5-45be-b032-d82e2ae9afc8.png "Points of Interest Selected") | 
|:--:| 
| ***Figure 26:*** *Points of Interest selected* |

### Facilities Filter
Similar to the [Incidents Filter](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox/#incidents-filter) parameter, to select the fire stations as our end points, we need to filter the Points of Interest feature layer. <p>
We can use the Facilities Filter SQL expression builder to add the "fire_station" class as a filter.

| ![image](https://user-images.githubusercontent.com/44957830/170812944-43921f4f-e9ce-49ec-98c6-74a9b3668a85.png "Fire Station Class Filter") | 
|:--:| 
| ***Figure 27:*** *Fire station class filter* |

## Route Analysis
For the last section, we've set up everything we needed to prepare for the route analysis, and now we're adjusting the analysis itself.

| ![image](https://user-images.githubusercontent.com/44957830/170813635-dcb91015-0f49-4638-8bc7-0bfea232d14b.png "Route Analysis Section") | 
|:--:| 
| ***Figure 28:*** *Route analysis section* |

### Number of Facilities
The number of facilities is an optional parameter that can produce more than one route for _each_ starting point. For example, if we wanted to find the nearest _two_ fire stations for each hotel, we'd put a two. However, in this example, we’ll leave it blank which will result in one fire station found per hotel.

### Analysis Name
This tool ultimately produces a feature layer consisting of the found routes. Just like any other feature layer, it needs a name to describe its features or purpose. <p>
For the sake of simplicity, we'll name it "Hotels to fire stations".

| ![image](https://user-images.githubusercontent.com/44957830/170813983-d48c7828-72b5-4b5f-bd24-bb0ef5865113.png "Analysis Name") | 
|:--:| 
| ***Figure 29:*** *Analysis name* |

## Running The Tool
To run the tool, click on the Run button.

| ![image](https://user-images.githubusercontent.com/44957830/170768635-32f953fa-e3f3-4373-b7b5-af375f9d6f8f.png "Run Button") | 
|:--:| 
| ***Figure 30:*** *Run button* |

### View Details
When the tool is running, click on View Details to view the tool's progress.

| ![image](https://user-images.githubusercontent.com/44957830/170773360-735ac35a-9e0f-43fc-864d-150a7b501d06.png "Tool Running") | ![image](https://user-images.githubusercontent.com/44957830/170814133-52307e7b-067a-405e-9954-6af0547347d8.png "Messages") |
|:--:|:--:|
| ***Figure 31:*** *Tool running* | ***Figure 32:*** *View Details messages* | 

As the tool runs, messages are printed out as significant sections in the code are reached. **Figure 32** illustrates the messages to be expected.

## Results
The results of analysis will be automatically displayed on the map.

| ![image](https://user-images.githubusercontent.com/44957830/170814832-e47bd5e8-9bf2-448f-b4ab-e12dacbb4f9a.png "Route Analysis Results") | 
|:--:| 
| ***Figure 33:*** *Route analysis results* |

As denoted by the colored circles in **Figure 33**, the **yellow** circles are the **hotels**; our starting points. Each route produced is a unique color heading from the hotels to the nearest **fire stations**; our end points, circled in **green**. Every route produced avoids any **bridge** too badly damaged like the ones circled in **red**. <p>
Any bridge with a damage state of _Slight_ or greater will be considered too badly damaged to safely go across, and therefore will be avoided in the analysis. <p>
As a result, with the ability to select different feature layers as our starting and end points, and also have the flexibility to filter them, this tool is capable of finding optimal routes all while avoiding damaged bridges, resulting in a helpful tool for disaster planning.

