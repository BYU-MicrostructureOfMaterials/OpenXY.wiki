##_**Test to make sure EMsoft works independent of OpenXY**_   
   * Create the xtal material file   
      * Enter the following into the Terminal to launch the xtal file generator:   
      **EMmkxtal**   
      * Follow the prompts and input all of the crystal structure information   
      * Save the file as 'material.xtal' (i.e. Al.xtal.  Follow this pattern for every file).   
         * **NOTE:** See the 'Supplemental Programs' documentation to learn how to use the New Material GUI if your material name is not already in OpenXY.   
   * Create the '.nml' files by using a template.  To create a template, open up the terminal, change directories to your EMdata folder (cd /direct/path/EMdata) and create the corresponding template by typing one of the following bolded and italicized commands:   
   Monte Carlo file: _**EMMCOpenCL -t**_   
   Master file: _**EMEBSDmaster -t**_   
   EMEBSD file: _**EMEBSD -t**_   

***

![template](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/template.png)
 
***

