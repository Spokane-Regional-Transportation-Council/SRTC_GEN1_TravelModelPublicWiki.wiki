The SRTC Travel Demand Model produces model outputs within the Visum version file, and aggregated summaries stored in csv files and other formats.

# Within Visum Objects

Many model outputs are stored within their respective Visum network objects. These include:

* Zone household breakdowns by size, income, workers, children, and adults from the household submodel
* Link flows, congested speeds and times, volume/capacity ratios, etc.
* Connector flows
* Transit line route boardings, alightings, transfers, wait times, linked trips, and unlinked trips 
* Transit stop points boardings, alightings, and transfers

# Saved Outside Visum

## Outputs Folder

During the Model_Runner.xml procedure sequence, the 'SRTC_Output_Processing.py' script is run. This script creates a timestamped folder named 'ModelRun_(DATE)-TIME' within the 'Outputs' folder to hold all model outputs from that run. This timestamped folder contains 4 subfolders:

#### Assignment Results

This folder contains 7 csv files with summaries of each model period's roadway assignment. The periods are:

Period | Time range
-- | --
AM | (6am - 9am)
Midday | (9am - 3pm)
PM | (3pm - 6pm)
Night | (6pm - 6am)
AM Peak Hour | (7am - 8am)
PM Peak Hour | (5pm - 6pm)
Daily | (24 hours)

#### Matrices

This folder contains 1 csv file with all private transportation mode matrices by time period in list format. This includes the 7 time periods above broken down by LOV, HOV, LCV, Trucks, External Auto, and External Trucks.

#### Model Reporting

This folder contains csv files with summary statistics about different facets of the model. These include:

File | Description
-- | --
Count_Station_Summary.csv | Number of count stations by source and classified/non-classified
Matrix_Summary.csv | Contains the sum of all OD Demand matrices (no skims)
Mode_Shares_Summary.csv | Percentage of trips by mode and purpose
Model_Summary.csv | Overall summary of various model statistics
Total_Internal_Person_Trips_Summary.csv | Sum of internal person trips by purpose
Transit_Trips_Summary.csv | Transit trips by period and transit mode
Travel_Time_Corridor_Summary.csv | Free-flow vs. Congested travel time and level of service for corridors in the model region
Trips_By_Mode_Summary.csv | Number of trips by mode and purpose
Vehicle_Trips_Matrices_Summary.csv | Sum of vehicle trips by mode and period
Vehicle_Trips_Summary.csv | Sum of vehicle trips by mode, period, and internal vs. external
Volume_Corridor_Summary.csv | Volumes and level of service for corridors in the model region

#### Network

This folder contains a shapefile export of the model link network and a csv file with the output attributes of the links, such as flows and travel time. This table can be joined to the shapefile in GIS, whereas exporting the fields with the shapefile will truncate them.

#### Transit Trips Summary

The Transit trips summary contains transit trips split into peak and off-peak bins. The SRTC GEN1 model carries forward previously developed methods for separating transit trips by allocating trip-purposes into either peak or off-peak bins, shown below:

Period | Trip Purpose
-- | --
Peak | Home-based work
Peak | Home-based school
Peak | Home-based college
Off-peak | Home-based other
Off-peak | Home-based retail
Off-peak | Non-home based
