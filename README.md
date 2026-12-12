# Predicting LA28 Olympic Facility Heat

<img width="1200" height="675" alt="Los-Angeles-Memorial-Coliseum-2_Photo-Credit-LA-Coliseum" src="https://github.com/user-attachments/assets/40d26d68-f2a6-4857-ae5f-2928164c230b" />
Photo from [NBC Los Angeles](https://www.nbclosangeles.com/news/local/los-angeles-memorial-coliseum-will-celebrate-its-centennial-anniversary-with-a-bang-in-2023/2974144/)

# About
The purpose of this repository is to predict the relative heat during summer of the LA28 Olympic Facilities using Python. This analysis is done to better understand trends heat of these Olympic venues and inform which venues should be focused on for heat mitigation measures.

# Repository Structure
This repository is organized as shown below:
**Predicting-LA28-Olympic-Facility-Heat**
-data
  -
-.gitignore
-LICENSE
-OlympicHeat.ipynb
-README.md

# Data
This analysis uses three datasets; the first being the Landsat Collection 2 Level-2 surface temperature raster, which is accessed from the [Microsoft Planetary Computer STAC catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2), with a resolution of 100 meters and each pixel being 30 meters x 30 meters.
The second dataset the Los Angeles urban area which is pulled from the [US Census Bureau TIGER shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341).
The third data set are all the [LA28 facilities locations](https://www.olympics.com/en/la28/venues), cross verified with the venue listings on [wikipedia](https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics).

# References

U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Dec. 12, 2026]

U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Dec. 12, 2026]

LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Dec. 12, 2026]

Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Dec. 12, 2026]
