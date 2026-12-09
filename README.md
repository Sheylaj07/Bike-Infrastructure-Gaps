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



Data structure: tabular

Description: One row per place of interest locations with details including SEGMENTID, PLACEID, FACILITY TYPE, BOROUGH  CODE, FEATURE NAME.

File: 'NYC_POI_2026.csv'

Example:
![input](POI input data.png)

**Output:**

Data structure: dataframe

Description: One row for each POI estimated to be more than 250 meters from nearest current bike route coordinate. This is a potential bike infrastructure gap. Total of 4120 rows.

File: priority_gaps.csv

Example:

      
