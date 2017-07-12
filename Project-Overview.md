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

* Identify GI boundaries
   * GI is installed to benefit a whole street/block not just the nearest trees. Boundaries will be focused around streets.
   * Use “add feature” tool to create rectangles the length of the street block where GI is located and 50 ft thick. If possible, keep boundaries along streets. If GI is not by street, use same method for dimensions except place rectangle with GI centered.
 
* Identify boundaries for trees with no GI
   * Create new shapefile. Use same method as GI to create rectangles except the locations should be shifted about 1 to 2 streets over from the GI boundaries. Create same number of polygons as there are for GI boundaries.
   * Ensure areas chosen for no GI have minimal environmental differences except presence/absence of GI (industrial area, minimal trees, parks/campuses that would be heavily irrigated)
 
4) Comparing tree growth / loss

* Gather data on height differences in QGIS
   * Subtract 2008 canopy height models from 2015 for both washes. This creates height difference models.
   * Using "Zonal Statistics" tool, select height difference model raster and one of the boundary layers (GI or no GI). This creates a new layer that has statistics for raster within each polygon of boundary layer
   * Save statistics vector layer as a csv file
   * Repeat same process for second boundary layer

* Perform Statistical Analysis
   * Open csv files in Excel. There will be a several lists of statistical values, including one for "mean" values. This represents the average change in height within each polygon in the boundary layer
   * Open [Data analysis](https://support.office.com/en-us/article/Load-the-Analysis-ToolPak-6a63e598-cd6d-42e3-9317-6b40ba1a66b4) add-in and select "t-Test: Two-sample Assuming Unequal Variances"
   * Select no GI mean values as data for variable one, and GI mean values for variable two.
   * Select alpha value of 0.05 for 95% confidence interval then click "okay"
   * A table will be created with the mean, variance and observations for each variable. The table will also include P values for a one tail and two tail t-test. 
   * One-tail tests whether the probability of GI mean height difference will either be greater than or less no GI mean height difference, but not both. On the other hand, the two-tail tests the probability of both.
   * To reject the null for one tail, the P value must be less than 0.05. For two tail, the P value must be less than 0.025. 
