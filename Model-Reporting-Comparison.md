The model contains functionality to compare certain model reporting outputs between scenarios. Comparison is available for the Model_Reporting tables:

* Model Summary
* Travel Time Corridors
* Volume Corridors

After running 2 scenarios, follow these steps to compare their results:

#### 1. Open SRTC_Settings.csv in the SharedData folder

![IMG9](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/276cbc7c-b4cc-42ca-9435-1f7c4ffb9d98)

#### 2. Edit the 'Value' field for 'Reporting_Scenario_0' and 'Reporting_Scenario_1' in SRTC_Settings.csv

![IMG10](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/4beaec07-7127-465c-bfd8-31f0719d78f2)

Change these cells to contain the Folder names, not the full file paths, for the outputs of the 2 scenarios. 'Reporting_Scenario_0' should be the control scenario to be compared against, so usually the earlier year and/or scenario lacking network changes.

It is generally a good idea to rename the folders before making this change, as their default names are 'ModelRun_(DATE)-Time'. Changing them to something like 'Base_Output_Folder' and 'Future_Output_Folder' (as displayed the example above) will help avoid confusion.

#### 3. Save SRTC_Settings.csv and close out of the file

#### 4. In the Visum 22 scenario manager, open the 'Scenarios' tab and check Active for Code = 'Compare'. Run the scenario

![IMG11](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/d87eb0d8-3a40-4b64-995b-06617b14ec83)


#### 5. Find outputs in the 'Outputs' folder

The folder will have the format 'Comparison_[Scenario 0 Folder Name]&[Scenario 1 Folder Name]'. The folder will contain the 3 comparisons mentioned above

![IMG12](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/7a5839fa-f40d-4404-89f7-95674d371075)

