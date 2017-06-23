# Summary
Urbanization alters hydrological and ecological processes, which in turn have negative impacts on other parts of civil infrastructure and affect the health and growth of vegetation in cities.  Green infrastructure (GI) projects are implemented in order to protect habitat, offer flood protection, and limit the negative effects of urbanization on ecosystems and cities. GI additionally improves (i) surface runoff, (ii) phytoremediation of toxic chemicals, and (iii) the visual appeal of the landscape. These mitigation strategies are accomplished by capturing and redistributing stormwater within urbanized environments with varying levels of development. Increasing ground water availability should enable vegetation to grow more abundantly. This project evaluates the impact of GI projects across several urban areas, including neighborhoods, shopping centers, and a university campus in [Tucson, Arizona as measured by aerial lidar data from 2008 and 2015](http://www.library.arizona.edu/indexes/links/dbDetail.php?shortname=pag). Differences in tree size were calculated to represent tree growth / loss over time. Distribution of these differentials will be compared to green infrastructure placement to determine whether there is a significant difference in growth for presence and absence of green infrastructure.

# Goals

1) Identify change in vegetation over time

* Change in canopy volume

* Change in overall tree volume

2) Determine if there is greater growth / loss in vegetation where GI are implemented

3) Using GIS to categorize tree data

* Identify GI locations. 

   * GPS locations of GI within Bronx wash and High School wash received from [Jack Anderson]() and [Tyler Rockhill](http://has.arizona.edu/people/tyler-k-rockhill)

* Identify GPS coordinate boundaries for areas that would benefit from the GI. 
   * Use buffer feature in QGIS. Dimensions of GI provided along with coordinates. Buffer of approximately 3 meters around GI would be appropriate. 
   * Any trees within the buffer boundaries will be considered as trees in presence of GI. Clipping tool could be used to separate trees. 
   * Trees not within these boundaries will be considered trees absent of GI. 

4) Comparing tree growth / loss

* Identify tree growth within GI boundaries and outside GI boundaries (be more specific)
* Statistical analysis will determine whether a significant difference in tree growth exists between the two categories. 
   * Most likely will be done using a two sample t-test in R. 