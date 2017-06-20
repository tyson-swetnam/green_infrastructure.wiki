# Summary
Urbanization alters the hydrologic and ecological processes affecting vegetation in cities.  Green infrastructure is implemented in order to counteract the effects of urbanization. This mitigation is accomplished by capturing stormwater that in turn offers habitat, flood protection, cleaner water, and water storage. Increased water availability should enable vegetation to grow more abundantly. This project looks to provide evidence that presence of green infrastructure will allow vegetation to grow in greater volume compared to areas where green infrastructure is not present. This investigation will use lidar data of urban areas in Pima County, Tucson, Arizona, from 2008 and 2015.  Differentials in tree size will be calculated to represent tree growth. Distribution of these differentials will be compared to green infrastructure placement to determine whether there is a significant difference in growth for presence and absence of green infrastructure.

# Goals

## Identify change in vegetation over time
- Change in canopy volume
- Change in overall tree volume

## Determine if there is greater growth in vegetation where green infrastructure is present

### Using QGIS to categorize tree data
- Identify GI locations. GPS locations of GI within Bronx wash and High School wash received from [Jack Anderson]() and [Tyler Rockhill](http://has.arizona.edu/people/tyler-k-rockhill)
- Identify GPS coordinate boundaries for areas that would benefit from the GI. Use buffer feature in QGIS but need to determine appropriate buffer size. Any trees within the buffer boundaries will be considered as trees in presence of GI. Trees not within these boundaries will be considered trees absent of GI. 

### Comparing tree growth
- Identify tree growth within GI boundaries and outside GI boundaries (be more specific)
- Statistical analysis will determine whether a significant difference in tree growth exists between the two categories. Most likely will be done using a two sample t-test in R. 