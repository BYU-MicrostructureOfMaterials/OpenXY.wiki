###Starting OpenXY
For installation instructions click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Installing-OpenXY).

These instructions assume a basic understanding of Matlab functionality.

1. Open and Run MainGUI.m in Matlab (accept any prompt to change folder)
2. Select the scan file (.ang or .ctf)
   * If a .ang file is selected, OpenXY attempts to find a grain file (.txt) with the same name in the same directory. If none is found, it will prompt the user to select the grain file.
   * If a .ctf file is selected, OpenXY attempts to find a .cpr file with the same name in the same directory. If none is found, it will cause an error.
3. Select the first image in the scan
   * All images files supported by the Matlab imread.m function are supported by OpenXY.
4. Set the output file
   * The name of actual outputs will have prefixes added to this name (see info window below button). 
   * OpenXY will automatically check if any files will be overwritten.
5. Change microscope settings
   * Open microscope settings from Settings|Microscope Settings menu (or press Cntl+M).
   * Change microscope settings to match the the scan.
6. Change Calculation Preferences
   * Open advanced settings from Settings|Advanced Settings (or press Cntl+A).
   * To change Reference Pattern type use the "Reference Image Type" dropdown:
     - Simulated: Uses kinematically simulated reference patterns to obtain absolute stress and stress data
     - Real-Grain Ref: Uses a real pattern automatically selected from a central portion of each grain
     - Real-Single Ref: Uses a real pattern manually selected by user by image index (In "Ref Image Index" box).

