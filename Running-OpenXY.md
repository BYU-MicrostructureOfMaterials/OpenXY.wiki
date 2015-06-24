###Running OpenXY
For installation instructions click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Installing-OpenXY).

###Overview of Running OpenXY
These are the basic steps of the analysis procedure:

1. Select Scan and set parameters using initial GUI's
2. Perform Pattern Calibration (Optional)
3. Perform Cross-Correlation Analysis
4. Perform Dislocation Density Calculation (Optional)
5. Plot Results

###Detailed Instructions on Running OpenXY
These instructions assume a basic understanding of Matlab functionality.

1. Open and Run MainGUI.m in Matlab (accept any prompt to change folder)
2. Select the scan file (.ang or .ctf)
   * If a .ang file is selected, OpenXY attempts to find a grain file (.txt) with the same name in the same directory. If none is found, it will prompt the user to select the grain file.
   * If a .ctf file is selected, OpenXY attempts to find a .cpr file with the same name in the same directory. If none is found, it will cause an error.
3. Select the first image in the scan
   * All images files supported by the Matlab imread.m function are supported by OpenXY. This includes .jpg, .tiff, .bmp, .png, and .gif formats.
4. Set the output file
   * The name of actual outputs will have prefixes added to this name (see info window below button). 
   * OpenXY will automatically check if any files will be overwritten.
5. Change microscope settings
   * Open microscope settings from Settings|Microscope Settings menu (or press Cntl+M).
   * Change microscope settings to match the the scan.
6. Change Calculation Preferences
   * Open advanced settings from Settings|Advanced Settings (or press Cntl+A).
   * For more info on the advanced settings menu click here:
   * To change Reference Pattern type use the "Reference Image Type" dropdown:
     - Simulated: Uses kinematically simulated reference patterns to obtain absolute stress and stress data
     - Real-Grain Ref: Uses a real pattern automatically selected from a central portion of each grain
     - Real-Single Ref: Uses a real pattern manually selected by user by image index (In "Ref Image Index" box).
7. Change ROI/Image Preferences
   * Open ROI settings menu from Settings|ROI Settings (or press Cntl+R)
   * For more info on the ROI Settings menu click here
8. Select Scan Type
   * Use "Scan Type" dropdown menu on MainGUI
   * Both Square and Hexagonal scans supported
   * Select Square scan type for line scans
9. Select Material
   * Use "Material" dropdown menu on MainGUI
   * Manually select from the list of materials OR
   * Set to auto-detect prior to selecting the scan file (Step 2). If the auto-detect can't recognize the material specified in the grain or .cpr file, it will display a warning message
   * For info on adding/editing a material, click here
10. Select Number of Processors
   * Use "Processors" dropdown menu on MainGUI
   * Defaults to one less than the total number of processor cores available
   * OpenXY detects the number of processor cores available for parallel processings (logical cores not included)
   * Select 1 core to disable parallel processing, and select more cores for faster calculation time
11. Enable/Disable Pattern Center Calibration
   * Check the "PC Calibration" checkbox on MainGUI to enable PC Calibration
   * For more info on PC Calibration click here
12. Enable/Disable Display Shifts
   * Check the "Display Shifts" box to enable output of Strain Tensor to command window through each cross-correlation iteration
13. Run OpenXY
   * Select the green "Run" button on MainGUI to start the cross-correlation analysis
   * PC Calibration will appear if selected
14. Display Results
   * The Output Plotting window will appear upon completion of the analysis
   * Generate plots from list of available parameters
   * For more info on Output Plotting click here

###Advanced Settings
