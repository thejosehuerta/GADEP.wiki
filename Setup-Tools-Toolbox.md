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

While the Disaster Impact tool will be the tool we use to perform our damage impact analysis, it doesn't work for just _any_ feature layer. We'll need to use the Preparation For Disaster Impact tool to prepare the feature layer for the Disaster Impact tool.

### Necessary Fields
In order for a feature layer to be compatible with the Disaster Impact tool, it is required to have certain fields and values. These fields and their values will be read and updated by the Disaster Impact tool, ultimately resulting in the EP and damage state values we're looking for. <p> 
If these fields and values are not present, the Preparation For Disaster Impact tool can add them.

| Field     | Calculated? |
|-----------|-------------|
| M81_PGA   | Yes         |
| M84_PGA   | Yes         |
| M87_PGA   | Yes         |
| M90_PGA   | Yes         |
| Frag_no   | No          |
| EP        | No          |
| Hazard    | No          |
| Damage    | No          |
| IM        | No          |
| LONG_CALC | Yes         |
| LAT_CALC  | Yes         |

If a field is calculated, it means the tool is capable of calculating values for it. If a field is **not** calculated, a value will not be calculated for it (i.e., the field will be created, but no values will be added). <p>

## Preparation

## Calculations

## Output



