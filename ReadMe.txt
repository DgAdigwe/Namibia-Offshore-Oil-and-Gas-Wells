Namibia Offshore Oil & Gas Wells — QGIS Project

Overview
The project compiles well-location information from public news and industry sources, georeferences discovery/appraisal locations reported in articles, and places points on an OpenStreetMap (OSM) base map to show spatial relation to the Namibian coast and permit blocks.

sources used
-Oil resource uplift comes to light in Namibian offshore basin’s ‘sweet spot’. Namibia Oil & Gas — May 21, 2025. (Source article reporting resource uplift and PEL 94/Walvis Basin). — https://namibiaoilandgas.com/2025/05/21/oil-resource-uplift-comes-to-light-in-namibian-offshore-basins-sweet-spot/
-Galp, Rhino Resources wells offshore Namibia both make discoveries. Offshore (Jeremy Beckman) — Feb 25, 2025. (Reports on Mopane and Sagittarius wells and brief well identifiers). — https://www.offshore-mag.com/regional-reports/africa/news/55270595/galp-rhino-resources-wells-offshore-namibia-both-make-discoveries
-NAMCOR historical and technical pages and PDFs (background on Namibia onshore & offshore exploration activities; technical data holdings and regional maps). Examples: NAMCOR history/overview pages and offshore regional PDF hosted on namcor.com.na. (Various pages accessed during project preparation.) — https://www.namcor.com.na/

Important: the articles above are the reporting sources used to identify named wells / discoveries (Mopane, Sagittarius, Venus, Capricornus etc.). Most news articles give descriptive locations (e.g., permit/PEL number and water depth, and distance from coast or other fields) but do not always provide explicit X/Y coordinates. For accurate production / drilling coordinates you should obtain official well location datasets from regulators, operator technical releases, or NAMCOR data services.

Methodology
1. Create a new QGIS project

2. Add OSM basemap (to show relation to the Namibian coast)

3. Import Maps and Georefernce 
Maps are imported into QGIS and using georeference tool are referenced to basemap 

4. Create the wells point layer
Layer → Create Layer → New GeoPackage
wells are then obtained from referenced map and saved in geopackage

5. Styling the wells layer
Use categorized symbology the different well operators are shown

6. Create a layout (map export)

Project → New Print Layout.
Add map frame, legend, scale bar, north arrow, and a text box with source statement
Export to PNG for presentation

Disclaimer
The mapping project are for research/visualisation purposes only. Well locations derived from news reports are approximate unless authoritative coordinates are provided by NAMCOR or operators. The author accepts no responsibility for decisions made on the basis of approximate locations.


Author

Prepared by: Dimnaka Adigwe
adigwenaka@gmail.com
https://www.linkedin.com/in/dimnaka-adigwe-164b10168