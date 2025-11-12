# OSU Thesis: Evacuation Planning (Costa)

**Context.** This case study summarizes how GADEP was used in Fabricio Costa's M.S. thesis at Oregon State University: *Geospatial Analysis for Disaster Evacuation Planning After Cascadia Subduction Zone Earthquake* (2022). The study modeled evacuation network impacts and routing decisions for Cascadia earthquake scenarios. 

**Thesis:** https://ir.library.oregonstate.edu/concern/graduate_projects/gh93h7899

---

## GADEP Modules Used

- **Disaster Impact** – Identifies road network segments and nodes affected by earthquake damage scenarios
- **Disaster Route Analysis** – Generates optimal evacuation routes avoiding damaged infrastructure

**Typical inputs:**
- Road network (shapefile/geodatabase)
- Critical facilities (schools, hospitals, fire stations, shelters)
- Hazard layers aligned with Cascadia earthquake scenarios (liquefaction zones, landslide susceptibility, bridge damage probabilities)

**Outputs:**
- Impacted links and nodes (GIS layers)
- Alternative evacuation routing maps
- Accessibility metrics (travel time, route distance, population served)

---

## Stakeholder Validation & Industry Impact

**Presentation to Cascadia Lifelines Program (CLiP) Coalition (May 13, 2022)**

The GADEP methodology and Fabricio Costa's evacuation planning case study were presented to the Cascadia Lifelines Program coalition in a research briefing titled "Finding Optimal Access Routes Based on Transportation Infrastructure Failures," delivered by Dr. Joseph Louis (Faculty Advisor, Oregon State University).

**Coalition members present included:**
- **Bonneville Power Administration (BPA)** – Federal power grid operator managing Pacific Northwest electricity transmission
- **Oregon Department of Transportation (ODOT)** – State infrastructure authority responsible for highway/bridge network
- **Portland General Electric (PGE)** – Major regional electric utility serving 900,000+ customers
- **NW Natural** – Natural gas infrastructure provider serving Oregon and Southwest Washington
- **Port of Portland** – Major West Coast maritime and airport transportation hub

**Case Study Featured:**  
The presentation included two dedicated slides showcasing the "Case Study: Route Analysis in Coos Bay - Master's Project – Fabricio Costa," demonstrating:
- Evacuation route optimization for Cascadia earthquake scenarios (magnitude 8.1 vs. 9.0)
- Quantified infrastructure damage impacts on emergency access routes (2.82 miles vs. 7.75 miles route lengths)
- Real-world application of GADEP tools for disaster preparedness planning

**Purpose:** Demonstrate practical application of GADEP for critical infrastructure resilience; validate evacuation routing methodology with federal/state infrastructure operators; discuss potential adoption for regional emergency response planning.

**Outcome:** The presentation validated the real-world applicability of GADEP for disaster preparedness. Stakeholder feedback informed refinements to the routing algorithms and damage scenario modeling. The case study demonstrated how GADEP enables "quantifying network interdependencies in terms of recovery times" and "prioritization of repair efforts."

**Program Context:** The Cascadia Lifelines Program ([[cascadia.engineering.oregonstate.edu](http://cascadia.engineering.oregonstate.edu/)](https://cascadia.engineering.oregonstate.edu/)) is a multi-year Oregon State University initiative addressing infrastructure resilience for the anticipated Cascadia Subduction Zone earthquake.

---

## Reproducible Workflow (Outline)

1. **Prepare network and hazard datasets**  
   - Document coordinate reference system (CRS) and data sources
   - Validate topology and attribute completeness

2. **Configure GADEP environment and dependencies**  
   - Follow installation instructions per the README
   - Verify ArcGIS Pro version compatibility

3. **Run Disaster Impact tool**  
   - Input: road network, hazard layers, damage thresholds
   - Output: GIS layers showing affected segments and nodes

4. **Run Disaster Route Analysis tool**  
   - Input: impacted network, origin/destination pairs (critical facilities, evacuation centers)
   - Output: feasible evacuation routes with travel-time estimates

5. **Export tables/maps; archive parameters for repeatability**

6. **Validate against scenario assumptions; note limitations and data quality considerations**

---

## Outcomes (Example Measures)

- **Network Impact:** Percentage of road links impacted under earthquake scenario assumptions
- **Route Redundancy:** Number of alternative routes between key origin/destination pairs
- **Travel Time Changes:** Relative increase in evacuation travel time along priority corridors  
- **Population Accessibility:** Number of residents able to reach evacuation centers within specified timeframes

---

## Reference

Costa, F. (2022). *Geospatial Analysis for Disaster Evacuation Planning After Cascadia Subduction Zone Earthquake*. Oregon State University. https://ir.library.oregonstate.edu/concern/graduate_projects/gh93h7899

---

## Related Resources

- [Cascadia Lifelines Program](https://cascadia.engineering.oregonstate.edu/)
- [GADEP Tool Description](https://cascadia.engineering.oregonstate.edu/cascadia-lifelines-program-products-and-tools/)
- Faculty Advisor: Dr. Joseph Louis, Associate Professor, Oregon State University School of Civil and Construction Engineering