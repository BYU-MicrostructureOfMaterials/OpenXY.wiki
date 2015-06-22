###Settings Structure
|Variable|Comment|
|--------|:------|
Settings.AccelVoltage|
Settings.SampleTilt|
Settings.SampleAzimuthal|
Settings.CameraElevation|
Settings.CameraAzimuthal|
Settings.AngFilePath|
Settings.GrainFilePath|
Settings.CustomFilePath|
Settings.FirstImagePath|
Settings.OutputPath|
Settings.DoUsePCFile|
Settings.PCFilePath|
Settings.DoParallel|
Settings.DoShowPlot|
Settings.Material|
Settings.ScanType|
Settings.ROISizePercent|
Settings.NumROIs|
Settings.ROIStyle|
Settings.ROIFilter|
Settings.ImageFilter|
Settings.HROIMMethod|
Settings.IterationLimit|
Settings.FCalcMethod|
Settings.GrainRefImageType|
Settings.KernelAvgMisoPath|
Settings.StandardDeviation|
Settings.DoPCStrainMin|
Settings.largefftmeth|
Settings.PixelSize|
Settings.ROISize|
Settings.LImageNamesList|
Settings.Angles|
Settings.XData|
Settings.YData|
Settings.IQ|
Settings.CI|
Settings.Fit|
Settings.ImageNamesList|Cell with path/filename for the image associated with each scan point
Settings.RefImageNames|Cell with path/filename for the reference image associated with each scan point (e.g. this will be the same image for all points in a grain)
Settings.Phi1Ref|First euler angle for reference pattern associated with each scan point
Settings.PHIRef|
Settings.Phi2Ref|
Settings.grainID|
Settings.XStar|Pattern center x-value for each point in the scan
Settings.YStar|Pattern center y-value for each point in the scan
Settings.ZStar|Pattern center z-value for each point in the scan
Settings.g|Adjusted rotation matrix for each scan point (this is only different from original rotation if using simulated pattern approach)
Settings.F|Deformation gradient tensor between reference and scan point for real pattern approach, or absolute deformation for simulated pattern approach
Settings.Fa|Deformation gradient tensor between scan point and selected neighbor in x-direction
Settings.Fc|Deformation gradient tensor between scan point and selected neighbor in y-direction
Settings.U|Strain tensor for each point (obtained from polar decomposition of F) - either relative to reference point (real pattern method) or absolute (simulated pattern)
Settings.Ua|Relative strain tensor between scan point and selected neighbor in x-direction
Settings.Uc|Relative strain tensor between scan point and selected neighbor in y-direction
Settings.SSE|'Sum-squared error' of ROI shifts between reference and scan pattern
Settings.SSEa|
Settings.SSEc|
Settings.NewAngles|Euler angles for Settings.g
Settings.AverageSSE|
Settings.data|See variables below
Settings.roixc|Center of ROIs in x direction
Settings.roiyc|Center of ROIs in y direction
Settings.data.cols|
Settings.data.rows|
Settings.data.IQ|
Settings.data.SSE|
Settings.data.SSEa|
Settings.data.SSEc|
Settings.data.F|
Settings.data.Fa|
Settings.data.Fc|
Settings.data.g|Same as Settings.NewAngles
Settings.data.phi1rn|Same as Settings.data.g but individual Euler angles
Settings.data.PHIrn|Same as Settings.data.g but individual Euler angles
Settings.data.phi2rn|Same as Settings.data.g but individual Euler angles
Settings.data.xpos|
Settings.data.ypos|

###Alpha_data Structure
|Variable|Comment|
|--------|:------|
alpha_data.r|
alpha_data.c|
alpha_data.Fa|
alpha_data.Fc|
alpha_data.alpha_total3|GND density calculated from column 3 of Nye tensor
alpha_data.alpha_total5|GND density calculated from 5 Pantleon conditions
alpha_data.alpha_total9|GND density calculated from all available elements of Nye tensor
alpha_data.alpha|GND density using whichever is the preferred method (durrently 3-term method**)
alpha_data.misang|Maximum misorientation between scan point and chosen neighbor points (x and y)
alpha_data.discount|Number of points not used in GND calc (due to high misorientation)
alpha_data.intensityr|Not currently used***
alpha_data.stepsize|Step size between neighbors used in GND calculation