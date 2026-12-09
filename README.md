# Bike Infrastructure Gaps in New York City 
URP 6295
# Urban Question 
How many gaps are there in the bike infrastructure network of New York City. Identifying such gaps can pinpoint vulnerable areas to work on improving and connecting with the bike network of the city. The more connected and maintained the bike network is, the more likely for higher safety conditions and ridership.
# Data 
**Source:**

Bike routes -> https://drive.google.com/open?id=1eJ_L7kh7sjDW1GTD97b7tvE-iBTbPgl4&usp=drive_copy

POI -> https://drive.google.com/open?id=1U6FJMstl_DQAUp59M46Gh_OVwkL5Xb_U&usp=drive_copy

Size:

Bike routes -> (29695, 25)

POI -> (20447, 21)

# Input and Output 

**Input:**

Data structure: tabular

Description: One row per bike route and it's infrastructure details including segmentid, street name, facilitycl, lanecount, bikeid, and boromentid. 

File: 'NYC_Bike_Routes_2026.csv'

Example: 
<img width="940" height="285" alt="Bike Route Input Data " src="https://github.com/user-attachments/assets/5761966b-e6f7-4a10-8179-ee7c9c5d2c3f" />


Data structure: tabular

Description: One row per place of interest locations with details including SEGMENTID, PLACEID, FACILITY TYPE, BOROUGH  CODE, FEATURE NAME.

File: 'NYC_POI_2026.csv'

Example:
<img width="972" height="207" alt="POI input data" src="https://github.com/user-attachments/assets/8b975ef3-e1eb-4196-8051-4e395a0b0cfb" />


**Output:**

Data structure: dataframe

Description: One row for each POI estimated to be more than 250 meters from nearest current bike route coordinate. This is a potential bike infrastructure gap. Total of 4120 rows.

File: priority_gaps.csv

Example:
<img width="872" height="595" alt="Output Data Potential gaps " src="https://github.com/user-attachments/assets/dee6b82c-c74f-488f-ad54-fa4279e506e3" />

Map version: 
<img width="585" height="522" alt="Map of output data " src="https://github.com/user-attachments/assets/463816b7-126f-4567-ad62-7f84581317b9" />

# Data loading code
`Bike_Infrastructure_Gaps.ipynb` loads the input data with Pandas:

<img width="1717" height="625" alt="Data loading code" src="https://github.com/user-attachments/assets/aee4c01b-0fa9-4686-b1c4-9c249a8f3bfd" />

# Plan 
**Next Steps**

-Filter out unusable areas for a bike route such as waterways and creeks.

-Convert POI data points into longitude and latitude coordinates 

-Use BallTree code to calculate distance from POI to nearest bike route

-Add a conditon filtering out POIs calculated to be more than 250 meters from bike route.

-Map the bikr route data and calculated points of potential gaps 

**How i will check work**

-Check that all results really pass the distance rule 

-Check for duplicate POIs 

-Check for non-bikable locations such as waterways

