## IMPORTANT: This model was calibrated and built in Visum 22. It will run in newer versions of Visum, but once it is opened in a newer version, that installation cannot be used in Visum 22 anymore. Results may vary slightly when running in newer versions of Visum.

# Local initialization of model system

The SRTC travel demand model requires the user to complete a series of steps to initialize the model system.

### 1. Install the model from its storage location in this Github repository

The preferable method for this is to first install the Github desktop application, then through that application, clone the repository to the desired location on the user's machine. 

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/056c6078-bc7e-4c76-bd0b-c9b1abcca843)

For Github version control, it is a good idea to then create a new repository branch off of the 'main' branch to prevent overwriting of the initial model system. 

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/a464b01b-776c-43c5-b529-8b948e27bba1)

Cloning the model repository and creating a new branch will allow for committing and pushing changes to Github and keep version control across different users.

Alternatively, downloading the model as a .zip and extracting the files works.

### 2. Run 'SRTC_Model_Setup.bat'

This file is located in the 'SRTC_GEN1_TravelModel' folder, in the model install location. Double click the file to run it and a command prompt will flash on the screen. This will initialize file paths for the model. The file paths will be changed to the user's location of the model files, which can be viewed in SRTC_Settings.csv, located in the SharedData folder.

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/7dade897-cdec-4579-98de-70c53bd6129e)

### 3. Copy the Custom Volume-Delay function files to the proper location on your specific machine

i. Open 'SRTC_GEN1_TravelModel.vpdbx' in Visum 22. Ignore any warnings about missing VDF files, they will be resolved once the below steps are complete.

ii. Navigate to the 'Basic settings' tab and click 'Edit base version'. A full Visum window will open after a few seconds

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/90813618-50fa-4bda-a396-ccef8eefbfe6)

iii. Open the 'General procedure settings' window by going to the upper ribbon and clicking 'Calculate' -> 'General procedure settings'

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/9002dc26-9bea-42f2-aad4-07448de8fdcf)

iv. On the left side of the window, click 'Calculation on compute node'

v. In the row with 'User-defined VD function DLLs', copy the 'Path'

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/982c13de-6b22-4745-a4f7-ef07fcbc097b)

vi. Open a new File Explorer window and paste the copied path into the file path bar (the 'url' bar). Keep the first File Explorer window with the model files open

vii. Within the model files, navigate to SharedData -> Misc -> UserVDF-DLLs

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/b46f47f2-a5a6-49d4-bccd-a102698244e7)

viii. Copy the 5 files from the model files UserVDF-DLLs folder and paste them into the location specified from Visum (should be open in the second File Explorer window)

ix. Close out of Visum 22 without saving any changes

Upon reopening 'SRTC_GEN1_TravelModel.vpdbx' in Visum 22, the warnings should be gone and navigating back to 'General procedure settings' -> 'Calculation on compute node' should show a non-zero value for 'Size' in the row with 'User-defined VD function DLLs'


