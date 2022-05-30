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
Let's say that we want to perform a damage impact analysis on water wells near the Oregon coast. We have a feature layer ready from a server we connected to that shows all water wells in Oregon.

| ![image](https://user-images.githubusercontent.com/44957830/170895826-44539608-0cfb-4cf0-b9e4-d645d7c1b59b.png "Water Wells In Oregon") | 
|:--:| 
| ***Figure 3:*** *Water wells in Oregon* |

While the Disaster Impact tool will be the tool we use to perform our damage impact analysis, it doesn't work for just _any_ feature layer. **We'll need to use the Preparation For Disaster Impact tool to prepare the feature layer for the Disaster Impact tool**.

### Necessary Fields
In order for a feature layer to be compatible with the Disaster Impact tool, it is required to have certain fields and values. These fields and their values will be read and updated by the Disaster Impact tool, ultimately resulting in the EP and damage state values we're looking for. 

| ![image](https://user-images.githubusercontent.com/44957830/171042383-c9b97f0f-ef48-4d25-98d5-11343e3fb9cd.png "Necessary Fields Table") | 
|:--:| 
| ***Figure 4:*** *Necessary fields table* |

The fields shown in **Figure 4** will be the ones added to the feature layer after the tool is finished running successfully. If a field is calculated, it means the tool is capable of calculating values for it. If a field is **not** calculated, a value will not be calculated for it (i.e., the field will be created, but no values will be added). <p>

These fields and values will be added and updated throughout the tool's three main sections.

## Preparation
The first section is responsible for making sure everything is set up for the rest of the sections.

| ![image](https://user-images.githubusercontent.com/44957830/170895885-ea205c02-f8d0-4985-8eec-306764425968.png "Water Wells Selected") | 
|:--:| 
| ***Figure 5:*** *Preparation section with water wells selected* |

### Input Feature
The Input Feature parameter will take in a feature layer as its parameter. As shown in **Figure 5**, this is where we'll put in the Water Wells feature layer.

#### Infrastructures.gdb
The first thing that will happen is a local copy of the feature layer will be created and added to the [Infrastructures geodatabase](https://github.com/thejosehuerta/GADEP/wiki/ArcGIS-Pro-Basics#infrastructures). <p>
It's not uncommon to be working with feature layers that are hosted on a server, database, or ArcGIS Online. Subsequently, unless you are the creator of these feature layers, you normally won't have access to edit them. This includes the ability to add the fields and values we need. <p>
By creating a local copy and adding it to the Infrastructures geodatabase, we'll have our own copy that we can edit all we want, and a dedicated location for it. <p>
**Everything from here on is working with the local copy of the feature layer**. Furthermore, because this copy will not appear on the map, but rather its data will be used in the later calculations. Therefore, by definition, **this copy is a feature class**.

#### Coordinates
The next thing that will happen is the addition of the `LONG_CALC` (longitude calculated) and `LAT_CALC` (latitude calculated) fields. <p>
The [Calculate Geometry Attributes tool](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/calculate-geometry-attributes.htm) is used to find the latitude and longitude points (in decimal degrees) for each feature in the feature class. <p>
Some feature layers usually already contain some kind of coordinate points, however, the addition of these new fields and points ensure consistency which makes the later calculations easier.

#### Remaining Fields
The [Add Field tool](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/add-field.htm) is used to add the remaining fields as shown in **Figure 4** to the feature class. 

#### Fragility  Numbers
The `Frag_no` field is short for "fragility number". Per **Figure 4**, this field is a part of the fields being added to the feature class. However, it is the only field that will require **you** to update its values. <p>

In the [Fragility Database](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources#fragility-database), the `Fragility_no` field uniquely identifies each record in the table. It also contains a `Metadata_description` field which briefly describes the type of infrastructure in the `Infrastructure_subclass`. 

| ![image](https://user-images.githubusercontent.com/44957830/171047521-708eaf6f-7841-4701-b366-7622b16c307e.png "Metadata_description and Infrastructure_subclass Fields") | 
|:--:| 
| ***Figure 6:*** *Metadata_description and Infrastructure_subclass fields* |

The `Infrastructure_subclass` field will contain every type of infrastructure that we have [fragility functions](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources#fragility-functions) for. Looking at the [Infrastructures geodatabase](https://github.com/thejosehuerta/GADEP/wiki/ArcGIS-Pro-Basics#infrastructuresgdb), we can see all four infrastructures that we have in our project. You won't have to worry about finding fragility numbers for these. <p>

However, **if you want to add new infrastructures to the project**, you will have to add the fragility numbers yourself. To do this:
1. Run the Preparation For Disaster Impact tool using the new infrastructure as the parameter,
2. Find the new infrastructure in the `Infrastructure_subclass` field in the Fragility Database,
3. Look at its metadata in the `Metadata_description` field.
4. Compare the metadata to the new infrastructure's attributes (e.g., if the new infrastructure is a water storage tank, it should have some field describing what material it's made out of, e.g., wood, steel)
5. Try and match a fragility number for every record in the new infrastructure's attribute table. 
6. Either fill in these fragility numbers manually or programmatically by [calculating](https://pro.arcgis.com/en/pro-app/latest/help/data/tables/fundamentals-of-field-calculations.htm) the `Frag_no` field.

The reason this process is more manual than everything else is because unfortunately the metadata in the Fragility Database is not very descriptive. Plus, it's not guaranteed that the infrastructure feature layer/class is going to have very descriptive information either. 

## Calculations
In the Calculations section, [PGA](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources#pga-peak-ground-acceleration) values are calculated for each earthquake magnitude:

| Earthquake Magnitude | PGA Field |
|:----|:--|
| 8.1 | `M81` |
| 8.4 | `M84` |
| 8.7 | `M87` |
| 9.0 | `M90` |

### Calculate PGA Values
These calculations are only done if the Calculate PGA Values checkmark box is checked (by default it is).

| ![image](https://user-images.githubusercontent.com/44957830/170895433-426ebb2a-3d86-47c5-a937-90e63976d06d.png "Calculate PGA Values") | 
|:--:| 
| ***Figure 7:*** *Calculate PGA Values* |

#### BridgePGAs
In this repository, we have an Excel file titled [`BridgePGAs`](https://github.com/thejosehuerta/GADEP/tree/main/PGA%20Values). It contains latitude and longitude coordinates for every bridge in [OHELP](https://github.com/thejosehuerta/GADEP/wiki/Data-Sources/#ohelp). It also contains PGA values for each earthquake magnitude.<p>
Using the [read_excel](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html?highlight=read_excel#pandas.read_excel) function from the [pandas](https://pandas.pydata.org/) library, we can read the `BridgePGAs` Excel table and contain it into a variable:
```python
    # Get the path of the file containing the PGA values.
    # This file is called "BridgePGAs.xlsx"
    filePath = os.path.join(pgasPath, "BridgePGAs.xlsx")

    # Create object containing the file's data
    file = pandas.read_excel(filePath, sheet_name=0)
```
 **The goal here is** to access these PGA values, then using this distance formula that calculates the distance between two different coordinates (the coordinates we just calculated in the `LONG_CALC` and `LAT_CALC` fields);
```python
# --------------------------------------------------------------------
# Finds the distance between two different coordinates (latitude and longitude in decimal degrees)
# Reference: https://www.youtube.com/watch?v=bzSnw-Iz6O8
# --------------------------------------------------------------------
def distance(pgaLat, pgaLong, objectLat, objectLong):
    return 6371 * math.acos(math.cos(math.radians(90-pgaLat))*
    math.cos(math.radians(90-objectLat))+
    math.sin(math.radians(90-pgaLat))*
    math.sin(math.radians(90-objectLat))*
    math.cos(math.radians(pgaLong-objectLong)))/1.609
```

We can find the distance between every feature in the feature class and the nearest bridge, and take that bridge's PGA values. <p>
For this example, after this section, every well in Oregon will have a PGA value for each PGA field (`M81`, `M84`, `M87`, `M90`).

## Output
Lastly, the last section handles the optional possibility of clipping our feature layer.

| ![image](https://user-images.githubusercontent.com/44957830/170897777-4d62f7aa-9408-42c3-859b-cdaf96faf02e.png "Output Section") | 
|:--:| 
| ***Figure 8:*** *Output section* |

### Clip Feature?
By default, the Clip Feature? checkmark box is unchecked. Checking it unhides the parameter below it called Clip Features. 

### Clip Features
The Clip Features parameter takes in a feature layer (in this case, a clip feature) and uses the [Pairwise Clip tool](https://pro.arcgis.com/en/pro-app/latest/tool-reference/analysis/pairwise-clip.htm) to use its features to clip (or crop) features from our first feature class. <p>
In this case, at this point we finally have the fields and values we need for wells in Oregon. However, we want to focus on wells closest to the coast. We have a feature layer, titled "GADEP Counties", that illustrates the region we're interested in.

| ![image](https://user-images.githubusercontent.com/44957830/170897669-866f1168-9fa9-461f-a28a-40729d460fce.png "GADEP Counties Feature Layer") | 
|:--:| 
| ***Figure 9:*** *GADEP Counties feature layer* |

From **Figure 9**, we can see the wells in the counties we want to focus on, and the wells outside of them. <p>
Using the Clip Features parameter, we can select the GADEP Counties feature layer to use them to clip the Water Wells feature class.

| ![image](https://user-images.githubusercontent.com/44957830/170897859-9808490e-3266-4fe4-a2f5-f151ba876b20.png "GADEP Counties Selected") | 
|:--:| 
| ***Figure 10:*** *GADEP Counties selected* |

Now we have everything to run the tool.

## Running The Tool
To run the tool, click on the Run button.

| ![image](https://user-images.githubusercontent.com/44957830/170768635-32f953fa-e3f3-4373-b7b5-af375f9d6f8f.png "Run Button") | 
|:--:| 
| ***Figure 11:*** *Run button* |

### View Details
When the tool is running, click on View Details to view the tool's progress.

| ![image](https://user-images.githubusercontent.com/44957830/170773360-735ac35a-9e0f-43fc-864d-150a7b501d06.png "Tool Running") | ![image](https://user-images.githubusercontent.com/44957830/170898078-5189fddf-5483-42ed-9a3e-cbf17143ceae.png "Messages") |
|:--:|:--:|
| ***Figure 12:*** *Tool running* | ***Figure 13:*** *View Details messages* |

As the tool runs, messages are printed out as significant sections in the code are reached. **Figure 13** illustrates the messages to be expected.

## Results
The results of the tool will be named after the feature layer (without any spaces) in the Infrastructures geodatabase.

| ![image](https://user-images.githubusercontent.com/44957830/170899051-2af908d3-bd8f-47f5-b3e5-29df700f149b.png "WaterWells In Infrastructures.gdb") | 
|:--:| 
| ***Figure 14:*** *WaterWells in Infrastrucutres.gdb* |

As mentioned before, because a copy feature class is created, it will not be automatically added to the map. Therefore, to see the see the results of the clip, it'll need to be added manually.

| ![image](https://user-images.githubusercontent.com/44957830/170899361-a7b6ab67-ee8f-4022-8197-f9afd2536e16.png "Add To Map Option") | ![image](https://user-images.githubusercontent.com/44957830/170899401-73da0794-b177-4055-8ce1-10e4c1ea5713.png "Clipped Water Wells") |
|:--:|:--:|
| ***Figure 15:*** *Add to map option* | ***Figure 15:*** *Clipped water wells* |

Now that the feature class is added to the Infrastructures geodatabase, **it is ready to be used in the Disaster Impact tool**.
