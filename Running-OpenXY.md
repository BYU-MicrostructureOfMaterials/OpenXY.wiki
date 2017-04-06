For installation instructions click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Installing-OpenXY).

### Contents
* Instructions:
   - [Overview of Running OpenXY](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#overview-of-running-openxy)
   - [Detailed Instructions on Running OpenXY](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#detailed-instructions-on-running-openxy)
* Explanation of individual Graphical User Interfaces (GUIs)
   - [MainGUI](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#maingui)
   - [Advanced Settings GUI](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#advanced-settings)
   - [ROI Settings GUI](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#roi-settings)
   - [Microscope Settings GUI](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#microscope-settings)
   - [PC Calibration GUI](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#pc-calibration)
   - [Output Plotting GUI](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#output-plotting)

### Overview of Running OpenXY
These are the basic steps of the analysis procedure:

1. Select Scan and set parameters using initial GUI's
2. Perform Pattern Calibration (Optional)
3. Perform Cross-Correlation Analysis
4. Perform Dislocation Density Calculation (Optional)
5. Plot Results

### Detailed Instructions on Running OpenXY
These instructions assume a basic understanding of Matlab functionality.

1. Open and Run RunOpenXY.m (calls MainGUI.m) in Matlab (accept any prompt to change folder)
2. Select the scan file (.ang or .ctf)
   * If a .ang file is selected, OpenXY attempts to find a Type I grain file (.txt) with the same name in the same directory. If none is found, it will prompt the user to select the grain file. Currently only Type I grain files are supported.  
   * If a .ctf file is selected, OpenXY attempts to find a .cpr file with the same name in the same directory. If none is found, it will cause an error.
3. Select the first image in the scan
   * All images files supported by the Matlab imread.m function are supported by OpenXY. This includes .jpg, .tiff, .bmp, .png, and .gif formats.
4. Set the output file
   * The name of actual outputs will have prefixes added to this name (see info window below button). 
   * OpenXY will automatically check if any files will be overwritten.
5. Change microscope settings
   * Open microscope settings from Settings|Microscope Settings menu (or press Cntl+M).
   * Change microscope settings to match the the scan.
   * For more information on microscope settings click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#microscope-settings)
6. Change Calculation Preferences
   * Open advanced settings from Settings|Advanced Settings (or press Cntl+A).
   * To change Reference Pattern type use the "Reference Image Type" dropdown:
     - Simulated: Uses kinematically simulated reference patterns to obtain absolute stress and stress data
     - Real-Grain Ref: Uses a real pattern automatically selected from a central portion of each grain
     - Real-Single Ref: Uses a real pattern manually selected by user by image index (In "Ref Image Index" box).
   * For more info on the advanced settings menu click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#advanced-settings)
7. Change ROI/Image Preferences
   * Open ROI settings menu from Settings|ROI Settings (or press Cntl+R)
   * For more info on the ROI Settings menu click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#roi-settings)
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
   * For more info on PC Calibration click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#pc-calibration)
12. Enable/Disable Display Shifts
   * Check the "Display Shifts" box to enable output of Strain Tensor to command window through each cross-correlation iteration
13. Run OpenXY
   * Select the green "Run" button on MainGUI to start the cross-correlation analysis
   * PC Calibration will appear if selected
14. Display Results
   * The Output Plotting window will appear upon completion of the analysis
   * Generate plots from list of available parameters
   * For more info on Output Plotting click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-OpenXY#output-plotting)

### MainGUI
![MainGUI](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/MainGUI.PNG)

1. **Select Subscan:** Opens a menu alowing you to selct a smaller sub-scan to run cross-correlation analysis on.
2. **Select Scan File:** Opens a window to select a .ang or .ctf fie. Automatically checks for the corresponding grain or .cpr file. Will display a warning message if none is found.
3. Once a file is selected using (2), the name of the scan file is displayed
4. Once a file is selected using (2), the folder of the scan file is displayed
5. Once a file is selected using (2), the size (rows x columns) of the scan is displayed
6. **Select First Image:** Opens a window to select the first image in the scan. All image types supported by the Matlab imread function are supported (includes .jpg, .tiff, .bmp, .gif, and .png). OpenXY will automatically attempt to verify if the image is the first image in the scan, and will query the user if a discrepancy is found.
6. Once an image is selected using (6), the name of the image is displayed
7. Once an image is selected using (6), the folder of images is displayed
8. Once an image is selected using (6), the size of the image is displayed [pixel height x pixel width (size in KB)]
10. **Select Output File:** Opens a window to select the location and base name of the output files. Automatically checks if any files will be overwritten
11. Once a file is selected using (10), the name of the results file (.mat) is displayed. "AnalysisParams_" is appended to the name specified in (9)
12. Once a file is selected using (10), the name of the corrected scan file (.ang or .ctf) is displayed. "Corr_" is appended to the name specified in (9)
13. Once a file is selected using (10), the output folder is displayed
14. **Scan Type:** Specifies the layout of the points of the scan. Select "Square" for a linearly aligned grid. Select "Hexagonal" for an offset grid pattern. Select "Square" for line scans.
15. **Material:** Select the material of scan. Select "Auto-detect" prior to selecting the scan file in (2) to allow OpenXY to attempt to identify the material from the grain or .cpr file. For more information on adding or editing materials click here
16. **Processors:** Specifies the number of cores assigned the Matlab Parallel Processing pool. Defaults to one less than the total number of cores (not including logical cores) available. Select 1 core to disable parallel processing (for now, the parallel processing toolbox is still required).
17. **Display Shifts:** Displays graphical representation of regions of interest (ROI) shifts during cross correlation. Not available with parallel processing, select 1 processor (16) to enable.
18. **Run Button:** Starts cross-correlation analysis. The analysis steps are outlined below:
   1. Extract information from scan file, correlate each point with an image file, and set up key variables.
   2. Perform cross-correlation using real or simulated reference images
   3. Calculated dislocation density (optional)
   4. Launch Output Plotting GUI
19. **Test:** Perform cross-correlation on a single image of the scan.
20. **Load Previous Analysis:** Loads previous settings from previous session. May not load any settings if no settings were selected the last time MainGUI was launched.
21. **Load Analysis:** Loads settings saved in a .mat file. File must contain a Settings structure. The output (AnalysisParams_...mat) file of a previous analysis may be selected to load the settings used in that analysis.
22. **Save Analysis:** Saves current settings to a .mat file that may be reloaded later
23. **Restore Default Settings:** Restores all settings to their initial settings when MainGUI is launched. This includes the scan, image, and output file selections.
24. **Esport Settings:** Exports the current settings to the MatLab workspace.
25. **Close:** Exits MainGUI and saves current settings to a temporary file (may be reloaded by (19))
26. **ROI Settings:** Launches ROI Settings GUI to edit image filter and ROI selection settings. For more information click here.
27. **Advanced Settings:** Launches Advanced Settings GUI to edit calculation options such as reference pattern type (real or simulated) and enable dislocation density calculation. For more information click here.
28. **Microscope Settings:** Launches Microscope Settings GUI to edit microscope settings such as acceleration voltage and sample title. For more information click here.
29. **PC Calibration:** Launches PC Calibration GUI. Uses strain minimization to correct the pattern center for each point of the scan, improving the accuracy of the strain calculation.
30. **Test Geometry:** Launches the Test Geometry GUI to test the accuracy of the geometry calibrations for the scan.
31. **Open All Menus:** Opens all menu GUIs.

### Advanced Settings
![Advanced Settings GUI](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/Advanced.PNG)

1. **Reference Image Type:** Specifies the type and location of the reference images used in the cross-correlation analysis
   * Simulated: Kinematically simulated patterns. Allows for absolute strain measurement.
   * Real-Grain Ref: Selects a single reference pattern from a central position in each grain
   * Real-Single Ref: User selects a reference image in (2) using the image's index ((2) will change from "Iteration Limit" to "Ref Image Index" when a Real reference pattern method is selected.)
2. **Iteration Limit** OR **Ref Image Index:** 
   * Iteration Limit: Specifies the number times the analysis will loop through the cross-correlation algorithm. For more information on the calculation click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Detailed-Description-of-Functionality)
   * Ref Image Index: For "Real-Single Ref" selection in (1), selects the image to be used as the reference pattern for the entire scan.
3. **Standard Deviation:** Specifies the number of standard deviations of error to determine outlier ROI shifts to be removed. Typical values are between 2-4.
4. **Misorientation Tol (Degrees):** 
5. **Real Reference Selection:** 
   * IQ > Fit > Cl: 
   * Min Kernel Avg Miso: Enables (11)
6. **Calculated Dislocation Density:** Check to enable dislocation density calculation. Will add an alpha_data structure to output file containing dislocation density data. Enables (7)-(9).
7. **Split  Dislocation Density:** Enables (10)
8. **Number of Points to Skip:** 3 options
   * 'a': Runs all step sizes
   * 't': Run step sizes of 2
   * Positive integer: Number of points to skip

![Skip Points Help](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Code/SkipPoints.jpg)

9. **IQ Cutoff:**
10. **Split DD Method:**
11. *Select Kernal Avg Miso File:**
12. **Save & Close:** Saves all changes and returns to MainGUI
13. **Cancel:** Discards all changes and returns to MainGUI

### ROI Settings
The ROI Settings menu can only be opened once a scan file and first image have been selected in MainGUI
![ROI Settings GUI](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/ROISettings.PNG)

1. **Original Image:** Original EBSD image without any filters or alterations. Will be cropped to a square.
2. **Filtered Image:** EBSD image after filter values (9) are applied. Can be refreshed using (12)
3. **Simulated Pattern:** Equivalent Simulated Pattern for the first image. Use Filtering (9) to change filters
4. **ROI Size:** Size of each ROI in percent of entire image
5. *Number of ROI's:** Number of ROI's used in cross-correlation
6. **ROI Style:** 3 Options
   * Grid: Fixed number of ROIs at fixed locations on image arranged in a grid pattern. Do not exceed an ROI Size (4) of 33.
   * Radial: ROI's arranged in a radial pattern about the center of the image
   * Intensity: Centers each ROI on "bright spots" on the image
7. **ROI Filtering:** 1x4 numeric vector: [lower radius (pixels), upper radius, smooth lower radius filter switch, smooth upper radius filter switch]. Used in CalcF.m for error function filter. Filtered by custffx.m. If smooth switches are off, it cuts out high and low frequencies in FFT space; if switches are on it smooths the interface at the cut-offs.
8. **Image Filter Type:** 2 Options
   * Standard:
   * local thresh:
9. **Image Filter Values:** Same as ROIFilter (7), but for entire image. Called in GetDefGradientTensor.m to ReadEBSDImage.m to custimfilt.m.
10. **Save & Close:** Saves all changes and returns to MainGUI
11. **Cancel:** Discards all changes and returns to MainGUI
12. **Refresh Filtered Image:** Re-applies filter settings (8) and (9) to (2)
13. **Update ROIs:** Displays ROIs on (2) and (3).

### Microscope Settings
![Microscope Settings](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/MicroscopeSettings.PNG)

1. **Accel Voltage:** The strength of the electron beam set by the user in the SEM, in KeV.​
2. **Sample Tilt:** The inclination of sample surface with respect to the perpendicular to the electron beam. 70 deg is considered ideal for EBSP collection. The angle is converted to radians when stored in the code.
3. **Sample Azimuthal:** The anticlockwise angle between the positive x-axis of the phosphorus screen and the projection of the normal vector of the sample onto the xy plane of the phosphorus screen.
4. **Camera Elevation (deg):** The inclination of the camera normal to the horizontal. 
5. **Camera Azimuthal (deg):** The anticlockwise angle between the positive x-axis of the phosphorus screen and the projection of the normal vector of the camera onto the xy plane of the phosphorus screen.


### PC Calibration
Uses strain minimization on a number of selected points to correct the pattern center for each point in the scan. Allows for a couple plane fitting options.
![Pattern Center Calibration](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/NewGUI/Documentation/PCGUI.PNG)

1. **Image Toolbar:** Controls for manipulating the plots. Tools for rotation, panning, zoom in and zoom out, respectively.
2. **IQ Map:** Plot of image quality for entire scan. Shows calibration points once selected.
3. **Pattern Center:** Plot of pattern center (blue circle) and new pattern center (green) once calibrated. Fit planes are also used plotted when selected.
4. **Select Points:** Opens a duplicate plot of (2) to select the calibration points. For 2D scans a minimum of 3 points must be selected. Only 1 point is required for line scans. Select points using either mouse button. Use RETURN or right-click the last point to save the calibration points. Re-selecting the points will erase all previously selected points. For best results select points with high image quality evenly distributed over the entire scan.
5. **Calibrate:** Runs strain-minimization calibration on each of the calibration points. Runs in parallel when enabled.
6. **Read PC from TIFF:** Enabled only if a custom .tiff tag with PC info is detected in the first image (inside of MainGUI.m). Reads PC data for each point from the image. May be used instead of strain-minimization calibration.
7. **Save, Close and Run After Calibration:** Check before calibrating (5) to automatically continue on to cross-correlation analysis after calibration is complete.
8. **Screen Size:** Size of the phosphor screen in microns. Used only to calculate the Naive Plane Fit.
9. **Plane Fit Type:** 3 options
   * Naive Plane Fit: The calibrated points are averaged to approximate the location of the scan. The relative position of each scan point is determined using the sample tilt and the X and Y coordinates of the scan at the face value.
   * PC Data Fit: The calibrated points are used to fit a plane mapping the X and Y coordinates from the EBSD collection software to the pattern center at each point in a least squares sense. This method is not advisable except for very large scans due to the large amount of scatter in our PC calibration method.
   * From TIFF: Uses the values read from TIFF images. Only enabled after (6) is run.
   * None: The calibrated points are averaged to approximate the location of the scan. Each scan point is assumed to lie precisely at this location. This method is useful for very small scans or for scans that relied on the rastering of the stage and not the beam.
10. **Save and Close:** Select once calibration is completed to continue analysis. If no calibration exists, it will prompt to continue without calibration, return to the PC Calibration menu, or cancel and return to MainGUI. 
11. **Load PCCalc:** Opens a window to select an AnalysisParams_...mat results file with PC Calibration Data for the same scan. Allows the user to skip the time-intensive calibration procedure if repeating an analysis. Note that the GUI checks for compatibility between the selected scan file and the scan currently being analyzed. If successfully loaded, the user will be able to modify the Plane Fit Type and see the plots as normal.
12. **Save PCCal Results to Settings:** Saves entire calibration to results structure to be loaded by a subsequent analysis (10). Saves to Settings.PCCal structure. 


### Output Plotting
Generates several plots for displaying results from OpenXY
![Output Plotting](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/OutputPlotting.PNG)

1. **Load HROIM Output:** File name and path of AnalysisParams_...mat results file being analyzed. Selected using (5).
2. **Calculated:** List of parameters being analyzed. Selected using (6) and (7). Double-click to remove parameters and any corresponding components in (3).
3. **Components:** Individual components (plots) of calculated parameters listed in (2). Double-click to remove from the list.
4. **Plot Selected:** Plot all selected calculations (2) and their corresponding components (3)
5. **Select Results File:** Opens a window to select an AnalysisParams_...mat results file. Must contain the Settings structure. Must contain analysis_params structure to plot dislocation density. Will auto-detect line scans and add options to generate line-scan-specific plots.
6. **Available for Calculation:** Drop-down menu with all available plots:
   * Strain: Generates 6 plots of individual strain components
   * Dislocation Density: Generates 4 plots of dislocation density: 3 plots of individual components and 1 total.
   * Split Dislocation Density: 
   * Tetragonality: Not currently available
   * Line Scan Plots: Generates line plots of individual strain components and a separate plot of tetragonality. 
7. **Add to Plotted Measures:** Adds currently selected calculation in (6) to (2) and (3)
8. **Strain Min:** Minimum value of strain axis in strain plots
9. **Strain Max:** Maximum value of strain axis in strain plots
10. **Show Grain Boundaries:** 
11. **Dislo Min:** Minimum value of the dislocation axis in dislocation density plots
12. **Dislo Max:** Maximum value of the dislocation axis in dislocation density plots
13. **Set Dislocation Defaults:** Calculates (11) and (12) based on data.