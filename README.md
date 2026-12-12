GIS-based urban stormwater susceptibility screening in Rostock, Germany, using QGIS and spatial analysis.

## Project Overview

This project applies Geographic Information Systems (GIS) techniques to screen for potential stormwater-susceptible locations in Rostock, Germany.

The analysis combines digital elevation data and urban land-use information to identify areas where low-elevation terrain overlaps with urbanised land.

The project was developed using QGIS and demonstrates the application of spatial data processing and geospatial analysis to urban water management.

## Objectives

- Analyse urban terrain using a Digital Elevation Model (DEM).
- Classify elevation and terrain characteristics.
- Categorise land use into permeable, urbanised and other land-use types.
- Identify overlaps between low-elevation terrain and urbanised areas.
- Produce thematic maps to support preliminary urban stormwater assessment.

## Data Sources

- **Elevation:** DGM5 elevation data from the Mecklenburg-Vorpommern geodata service.
- **Land use:** Geofabrik OpenStreetMap data.
- **Municipal boundary:** Rostock municipal boundary WFS service.

## Methodology

1. Acquired and processed elevation and vector datasets.
2. Extracted relevant spatial features within the Rostock municipal boundary.
3. Classified elevation into five elevation classes.
4. Derived terrain information, including slope and hillshade.
5. Categorised land-use polygons into permeable, urbanised and other classes.
6. Identified low-elevation areas and converted the selected raster areas into vector polygons.
7. Applied spatial intersection to identify overlaps between urbanised land-use areas and low-elevation terrain.
8. Prepared a thematic map using the QGIS Print Layout.

## Tools and Skills

- QGIS
- Raster processing and classification
- Digital Elevation Model (DEM) analysis
- Vector overlay and intersection
- Spatial data management
- Thematic cartography
- Urban water and stormwater management

## Key Output

The final map highlights potential low-elevation urbanised areas in Rostock. These locations may warrant further investigation in the context of urban stormwater management.

## Limitations

This is a preliminary GIS-based screening study, not a validated flood-risk or hydraulic modelling assessment.

The analysis does not simulate rainfall, drainage-network capacity, surface-water flow or flood depths. OpenStreetMap land-use categories are used as approximate land-cover indicators and do not provide measured surface impermeability.

Further investigation using rainfall data, drainage infrastructure information and hydraulic modelling would be required for a comprehensive assessment.

## Author

Civil and Environmental Engineering | Water Resources Engineering

**Software:** QGIS

## Project Map

![Rostock Urban Stormwater Screening](rostock_stormwater_map.png)

[View the full-resolution PDF map](Rostock_Urban_Stormwater_Screening.pdf)
