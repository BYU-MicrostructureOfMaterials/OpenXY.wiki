##Running the included Steel Sample
A detailed walk-through of running OpenXY on a real scan
A \OpenXY... references refers to files within your local OpenXY directory, usually inside of C:\Users\[UserName]\Documents\GitHub\ for Windows users

1. Install OpenXY (for installation instructions click here)
2. Open and run \OpenXY\Code\RunOpenXY.m in Matlab
3. **Select Scan File:** Click "Select Scan File" and select \OpenXY\Data Sample (Steel)\Steel-Ferrite-Martensite 40000X w 1x1 Pats.ang
4. **Select First Image:** Click "Select First Image" and select \OpenXY\Data Sample (Steel)\Steel-Ferrite-Martensite 40000X w 1x1 Pats\Steel Ferrite-Martensite 40000X w 1x1 Pats_x0y0.jpg. Should open within scan file directory.
5. **Select Output File:** Click "Select Output File" and select \OpenXY\Data Sample (Steel)\[Your choice]
6. **Enable PC Calibration:** Check "PC Calibration"
7. **Enable Dislocation Density Calculation:** Go to Settings|Advanced Settings. Check "Calculate Dislocation Density". Click "Save & Close" to return to home GUI.
8. **Change Sample Tilt Angle:** Go to Settings|Microscope Settings. Change Sample Tilt to 75 degrees. Most scans are taken at 70 deg, but this TSL scan was taken at 75 deg. Click "Save & Close" to return to home GUI.
9. **Run Analysis:** Click the "Run" button to start analysis. The PC Calibration GUI will show up after a few seconds.
10. **Select Calibration Points:** Click "Select Points". A separate window will appear and your cursor will change over the window. Click at least 3 points (points with higher Image Quality are better). The save the points press the RETURN key or right-click your last point.
11. **Run PC Calibration:**  Click the "Calibrate" button. This will start up a parallel pool and run the strain minimization routine.
12. **Run PC