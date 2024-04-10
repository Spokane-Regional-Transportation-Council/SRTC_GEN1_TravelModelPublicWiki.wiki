## IMPORTANT: This model was calibrated and built in Visum 22. It will run in newer versions of Visum, but once it is opened in a newer version, that installation cannot be used in Visum 22 anymore. Results may vary slightly when running in newer versions of Visum.

# Local initialization of model system

The SRTC travel demand model requires the user to complete a series of steps to initialize the model system.

### 1. Install the model from its storage location in this Github repository

The preferable method for this is to first install the Github desktop application, then through that application, clone the repository to the desired location on the user's machine. 

![IMG1](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/4a6e3415-6828-4c35-bc66-531d987b3357)


For Github version control, it is a good idea to then create a new repository branch off of the 'main' branch to prevent overwriting of the initial model system. 

![IMG2](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/2bfab4aa-ab04-40fe-ad86-1bfc2a2d0a38)

Cloning the model repository and creating a new branch will allow for committing and pushing changes to Github and keep version control across different users.

Alternatively, downloading the model as a .zip and extracting the files works.

### 2. Run 'SRTC_Model_Setup.bat'

This file is located in the 'SRTC_GEN1_TravelModel' folder, in the model install location. Double click the file to run it and a command prompt will flash on the screen. This will initialize file paths for the model. The file paths will be changed to the user's location of the model files, which can be viewed in SRTC_Settings.csv, located in the SharedData folder.

![IMG3](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/403c4ec7-7703-4ec5-9a2d-196f61c94619)

### 3. Copy the Custom Volume-Delay function files to the proper location on your specific machine

i. Open 'SRTC_GEN1_TravelModel.vpdbx' in Visum 22. Ignore any warnings about missing VDF files, they will be resolved once the below steps are complete.

ii. Navigate to the 'Basic settings' tab and click 'Edit base version'. A full Visum window will open after a few seconds

![IMG4](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/5b21ee00-8615-4ac6-b8f0-9c544035c72b)

iii. Open the 'General procedure settings' window by going to the upper ribbon and clicking 'Calculate' -> 'General procedure settings'

![IMG5](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/5061f3d2-c5a1-4f2d-a47e-26295b6be6f4)

iv. On the left side of the window, click 'Calculation on compute node'

v. In the row with 'User-defined VD function DLLs', copy the 'Path'

![IMG6](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/067ab36d-a431-406c-aa3d-8d6ead2a8ce0)

vi. Open a new File Explorer window and paste the copied path into the file path bar (the 'url' bar). Keep the first File Explorer window with the model files open

vii. Within the model files, navigate to SharedData -> Misc -> UserVDF-DLLs

![IMG7](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/b9549aa1-af0d-4730-acfc-21f412813e12)

viii. Copy the 5 files from the model files UserVDF-DLLs folder and paste them into the location specified from Visum (should be open in the second File Explorer window)

ix. Close out of Visum 22 without saving any changes

Upon reopening 'SRTC_GEN1_TravelModel.vpdbx' in Visum 22, the warnings should be gone and navigating back to 'General procedure settings' -> 'Calculation on compute node' should show a non-zero value for 'Size' in the row with 'User-defined VD function DLLs'


