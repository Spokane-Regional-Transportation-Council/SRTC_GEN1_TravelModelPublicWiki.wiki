The model contains functionality to compare certain model reporting outputs between scenarios. Comparison is available for the Model_Reporting tables:

* Model Summary
* Travel Time Corridors
* Volume Corridors

After running 2 scenarios, follow these steps to compare their results:

#### 1. Open SRTC_Settings.csv in the SharedData folder

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/72a094c3-408a-4116-b6a5-94c67f075cb8)

#### 2. Edit the 'Value' field for 'Reporting_Scenario_0' and 'Reporting_Scenario_1' in SRTC_Settings.csv

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/d6481af5-ff32-4f04-bbca-909803668921)

Change these cells to contain the Folder names, not the full file paths, for the outputs of the 2 scenarios. 'Reporting_Scenario_0' should be the control scenario to be compared against, so usually the earlier year and/or scenario lacking network changes.

It is generally a good idea to rename the folders before making this change, as their default names are 'ModelRun_(DATE)-Time'. Changing them to something like 'Base_Output_Folder' and 'Future_Output_Folder' (as displayed the example above) will help avoid confusion.

#### 3. Save SRTC_Settings.csv and close out of the file

#### 4. In the Visum 22 scenario manager, open the 'Scenarios' tab and check Active for Code = 'Compare'. Run the scenario

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/fd532d84-bb17-4c68-b72f-bbe13c362f18)

#### 5. Find outputs in the 'Outputs' folder

The folder will have the format 'Comparison_[Scenario 0 Folder Name]&[Scenario 1 Folder Name]'. The folder will contain the 3 comparisons mentioned above

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/e37912e6-9dd9-4885-a17e-9d83696c909e)
