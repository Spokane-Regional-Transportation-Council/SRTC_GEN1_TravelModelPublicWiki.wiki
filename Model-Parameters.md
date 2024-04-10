The STRC Travel Demand Model has a significant number of model parameters, both within the model procedure sequence and saved externally.

## Within Visum Procedure Sequence

Many model parameters are included in the model procedure sequence and can be edited there directly. These include parameters for:

* Trip generation (internal, autos and trucks)
* Zone skimming
* Trip distribution (internal and external, autos and trucks)
* Mode choice
* Time of Day/PA to OD conversion
* Assignment (private and public transport)


## Saved Outside Visum

### SharedData Folder

The SharedData folder contains all of the model parameters that are stored outside of Visum. Within this folder, several sub-folders correspond to a variety of modeling functions:

#### Filter

This folder contains Visum filters for various network objects. These are used during model runs to apply functions to a subset of zones, links, nodes, etc.

Filter | Description
-- | --
AADT.fil | AADT > 0
AADT_Classified.fil | AADT_Auto > 0
ActiveLinksNodes.fil | TSysSet is not Blank (at least 1 mode is allowed)
CarTruckLinkNodes.fil | TSysSet contains "c" or "t" (Cars or Trucks are allowed)
External_TAZs.fil | No > 10000
Internal_TAZs.fil | No < 8000
Passenger_NonSpecGen.fil | SPEC_GEN_PASSENGER = 0
Zone_4610.fil | No = 4610
Zone_5511.fil | No = 5511

#### HH_Submodel

##### Outputs

This folder contains csv files that hold intermediate outputs of the household submodel before they are pasted into the Visum zone object table.

##### Params

This folder contains parameters for use in the household submodel, the script for which is described in the Scripts section below.

File | Description
-- | --
HHsize_income_2d_table.csv | Input table with household size - household income breakdown from census data
HHSizeModel.csv | Percentage of households of size (1, 2, 3, 4+) by average household size
IncomeModel.csv | Percentage of households of income (<25k, 25-50k, 50-75k, >75k) by average household income, indexed to regional income
NumberOfChildrenModel.csv | Model for number of households by number of children based on number of households by size, income, and workers
NumberOfWorkersModel_MNL.csv | Model for number of households by number of workers based on number of households by size and income

#### Misc

The Misc folder contains a few miscellaneous model parameters

File | Description
-- | --
Ext_Sta_Summary.csv | Contains external auto and truck trip inputs used in the model
vdf_lookup_table.csv | Contains capacity and delay parameters used in the Prep_VDFData script

#### Procedure_Sequences

The Procedure_Sequences folder contains the Visum procedure sequences. Upon delivery, the model is set up for 2 procedure sequences:

Xml file | Description
-- | --
Model_Runner.xml | This is the primary procedure sequence for running the SRTC model. It should not be overwritten, any alterations should be saved as a new .xml file.
Results_Comparison.xml | This procedure sequence contains the running of the Reporting_Comparison script. More information about this functionality is available in the Outputs section of this user guide.

#### Scripts

The SRTC model uses several Python scripts to customize model processes that cannot be feasibly built through Visum functionality alone.

Script | Description
-- | --
Calc_Skim_Gap.py | Calculates the skim gap in the network to determine if the assignment feedback loop should be followed
ControlType_Imputation.py | Imputes intersection control types for network nodes
HH_SubModel.py | Breaks households out by size, income, workers, children, and adults, with double and triple distributions as well
Logit_PnR_demand_SRTC_P1.py | Splits park & Ride demand into auto and transit legs, including lot choice, for peak trips
Logit_PnR_demand_SRTC_P2.py | Splits park & Ride demand into auto and transit legs, including lot choice, for off-peak trips
Logit_PnR_skim_SRTC_AM.py | Skims Park & Ride zones for peak periods
Logit_PnR_skim_SRTC_MD.py | Skims Park & Ride zones for off-peak periods
Prep_ExternalModel.py | Grows external trips (IX, XI, and XX) based on annual growth factors
Prep_TruckData.py | Grows truck employment by productivity factors for future years. Also fills in truck special generator zones trips
Prep_VDFData.py | Sets link and intersection capacity (for inbound links) based on control type, lanes, inbound link type, and intersecting link type
Reporting_Comparison.py | Compares results from 2 model runs. Used in Results_Comparison.xml procedure sequence. More information in the Model Reporting Comparison section
Skim_Adjustments.py | Edits walk, bike, and transit skims to prevent infeasible trips between far away zone pairs
SRTC_Output_Processing.py | Produces csv files with model statistics and matrices, as well as a shapefile and an accompanying table of the loaded model network. More information in the Model Outputs section
SRTC_Settings.py | Used in conjunction with Settings.csv within other model scripts to pull in correct file paths. Not for user editing
TwoWay_Fields_Fill.py | Fills TwoWay fields in the model network for validation. Also fills in 'Distinct' link field 

#### template

The template folder contains templates for model processes. 'SRTC_Settings_template.py' and 'SRTC_Settings_template.csv' should NOT be edited by the user, they are used in the 'Model_Setup.bat' file running to build 'SRTC_Settings.py' and 'SRTC_Settings.csv' respectively.

##### reporting

The csv files in this folder are used in the SRTC_Output_Processing script. The only ones that should be edited are:

File | Description
-- | --
traveltime_corridors_template.csv | This file can be edited when a new Travel Time Corridor is added to the model. Travel time corridors are single-direction, so 2 corridors and 2 rows in the table must be added if the user desires to include both directions of a corridor.
volume_corridors_template.csv | This file can be edited when a new Volume Corridor is added to the model. Volume corridors are defined for both directions of a route, so only 1 new row is required in the table for a new bi-directional corridor. Additionally, values in the fields 'PM Peak Hour LOS Table', 'Daily LOS Table', 'LOS Pct Adjustment', 'LOS PM Peak Additive Adjustment', and 'LOS Daily Additive Adjustment' must be manually input to the new rows. The tables and adjustment factors come from Florida DOT's level of service estimates for volume corridors, and an appendix is available in the Volume_LOS_Tables folder.



