This page goes over the Setup Tools toolbox, its tools, and how they work.

# Setup Tools.tbx Contents
The Setup Tools toolbox contains one script tool:
* Preparation For Disaster Impact

| ![image](https://user-images.githubusercontent.com/44957830/170886049-6973b0e2-db57-4c76-a72d-032d2c21d6b9.png "Setup Tools.tbx Contents") | 
|:--:| 
| ***Figure 1:*** *Setup Tools.tbx contents* |

# Preparation For Disaster Impact
The Preparation For Disaster Impact tool is a [script (or geoprocessing)](https://pro.arcgis.com/en/pro-app/latest/help/analysis/geoprocessing/basics/create-a-python-script-tool.htm) tool with one purpose: preparing [feature layers](https://pro.arcgis.com/en/pro-app/latest/help/mapping/layer-properties/feature-layers.htm) for the [Disaster Impact tool](https://github.com/thejosehuerta/GADEP/wiki/GADEP-Toolbox#disaster-impact-tool). 

| ![image](https://user-images.githubusercontent.com/44957830/170887270-ac7454f0-5d20-49fa-abef-afc789fc2056.png "Preparation For Disaster Impact Tool") | 
|:--:| 
| ***Figure 2:*** *Preparation For Disaster Impact tool* |

## Disaster Impact Tool Requirements
In order for a feature layer to be compatible with the Disaster Impact tool, it is required to have certain fields and values. These fields and their values will be read and updated by the Disaster Impact tool, ultimately resulting in the EP and damage state values we're looking for. <p> 
If these fields and values are not present, the Preparation For Disaster Impact tool can add them.

| Field     | Calculated? |
|-----------|-------------|
| M81_PGA   | Can be      |
| M84_PGA   | Can be      |
| M87_PGA   | Can be      |
| M90_PGA   | Can be      |
| Frag_no   | No          |
| EP        | No          |
| Hazard    | No          |
| Damage    | No          |
| IM        | No          |
| LONG_CALC | Yes         |
| LAT_CALC  | Yes         |



