# Summary
Urbanization alters hydrological and ecological processes, which in turn have negative impacts on other parts of civil infrastructure and affect the health and growth of vegetation in cities.  Green infrastructure (GI) projects are implemented in order to protect habitat, offer flood protection, and limit the negative effects of urbanization on ecosystems and cities. GI additionally improves (i) surface runoff, (ii) phytoremediation of toxic chemicals, and (iii) the visual appeal of the landscape. These mitigation strategies are accomplished by capturing and redistributing stormwater within urbanized environments with varying levels of development. Increasing ground water availability should enable vegetation to grow more abundantly. This project evaluates the impact of GI projects across several urban areas, including neighborhoods, shopping centers, and a university campus in [Tucson, Arizona as measured by aerial lidar data from 2008 and 2015](http://www.library.arizona.edu/indexes/links/dbDetail.php?shortname=pag). Differences in tree size were calculated to represent tree growth / loss over time. Distribution of these differentials will be compared to green infrastructure placement to determine whether there is a significant difference in growth for presence and absence of green infrastructure.

# Goals

1) Identify change in vegetation over time

* Change in canopy volume

* Change in overall tree volume

2) Determine if there is greater growth / loss in vegetation where GI are implemented

3) Using GIS to categorize tree data

* Identify GI locations. 

   * GPS locations of GI within Bronx wash and High School wash received from [Jack Anderson]() and [Tyler Rockhill](http://has.arizona.edu/people/tyler-k-rockhill). Coordinates given in WGS 84 and dimensions given in meters. 
   * Convert dimensions into feet. Save all data as csv file for each watershed


* Identify GI coordinate points in QGIS
   * Choose "Add Delimited Text Layer"
   * Select csv file for desired watershed. Choose "Point Coordinates". Select Longitude column for "X field" and Latitude column for "Y field". Select WGS 84 for CRS

* Convert GI coordinate system
   * Save GI point layers as a shapefile. Select current CRS (WGS 84)
   * Save shapefile again as another shapefile. Select desired CRS. Want to choose same CRS as raster layers that will be used. For this project the chosen CRS is EPSG 2223 which is in units of feet. This shapefile is now the GI coordinate vector layer

* Identify GI dimensions
   * Select "rectangles, ovals, diamonds (variable)" tool. Select GI coordinate vector layer. Choose rectangle as shape. There are options for "width field" and "length field". Choose either width or length for these field so that rectangles will be parallel with streets. 

* Identify GI boundaries
   * Under Vector tab, select "Geoprocessing Tools", then select "Fixed distance buffer". Choose vector layer for the GI dimensions. Distance will be in feet due to chosen coordinate system. Distance of 10 feet is an appropriate buffer for GI boundaries. Save buffer as a shapefile. This creates boundaries for trees that will utilize GI. 

* Identify boundaries for trees with no GI
   * Save GI boundaries as another shapefile. This allows for identical boundary sizes.
   * Select all polygons within this shapefile using selection tool
   * Using move feature, shift all polygons (decide best option for shift placement). Keep within same street block if possible
   * If any of these polygons still overlap GI boundary polygons, individually move these in the same manner. Still trying to keep within same street block

4) Comparing tree growth / loss

* In QGIS, subtract 2008 canopy height models from 2015 for both washes. This creates height difference models.
   * Using "Zonal Statistics" tool, select height difference model raster and one of the boundary layers (GI or no GI). This creates a new layer that has statistics for raster within each polygon of boundary layer
   * Save statistics vector layer as a csv file
   * Repeat same process for second boundary layer
