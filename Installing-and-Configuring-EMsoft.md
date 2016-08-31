## What is EMsoft?
   * Click [here] (https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Detailed-Description-of-Functionality#emsoft) to read a brief description of its functionality with OpenXY.

## Create Folder Structure   
   * Create two folders, each one under your user top directory.  Name the first "EMsoft" and the second "EMdata."   

***

![EMsoft outer folder](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/EMsoft_outer_Folder_copy.png)   

***

   Inside EMdata, create a folder named XtalFolder.   

***

![EMdata folder](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/EMdata_folder_copy.png)   

***

   NOTE: EMsoft will contain all of the code required to run the programs.  EMdata will hold all of your output files and data performed by EMsoft.  The input files end with '.nml.'  The output files end with '.h5.'  XtalFolder is where all of the '.xtal' (material crystal structure) files will be stored.   
## Download or Compile the Code
   * Download the code: http://muri.materials.cmu.edu/?p=858  
   NOTE: There is also a link to an [instruction manual] (http://muri.materials.cmu.edu/wp-content/uploads/2015/11/EMsoft.pdf) towards the top of the page.   

***   

![EMsoft website](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/website.png)   

***

   OR download the binary files from GitHub: https://github.com/marcdegraef/EMsoft   
   
* Unpack the file downloaded from the MURI website (if you chose to not compile).      
* Copy all of the downloaded or compiled code into the "EMsoft" folder and delete the "EMsoft-3.0-OSX" folder that was automatically created (if code was downloaded).     

***

![EMsoft folder](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/EMsoft_Folder_copy.png) 

***
  
## Download Additional Software
   * XCode is the preferred text editing app (do not use the default "TextEdit").
     * https://developer.apple.com/xcode/download/ 
   * The HDF5 viewer allows you to edit and view the output '.h5' and '.xtal' files.
     * http://www.hdfgroup.org/products/java/release/download.html   


## Environment Variables
* Path Variable
     * Open the terminal with admin privileges and type the following command:   
     **sudo nano /etc/paths**   
     NOTE: You will need to have **_Admin privileges_** and will be prompted to enter the password for your account.
     * Add the following to the end of the file:   
       **/Some/absolute/path/EMsoft/bin**   
     * Click ^X (control-X) then 'Y' then return to save it.

***

![etc_path](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/etc_path.png)   

***   

*  json file:
     * Open Terminal
     * Navigate to the EMsoft/bin folder using the following command, inserting the path to the folders made above in _Create Folder Structure_ (see example in the figure below).   
   **cd /Users/[USER]/[PATH]/[TO]/[EMSOFT]/EMsoft/bin**   
     * In the Terminal window, type the following command to run the EMsoftinit program.  This creates the configuration file inside the "[home].config/EMsoft" folder.

***

![EMsoftinit](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/EMsoftinit.png)

***
   
   * Follow the prompts to complete the file.  Below is a template preview:   

***

![json](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/json_file.png)

***

   * Finding the hidden [home].config folder (only needed for edits made to .json file after creation)
      * Enter the following command in the Terminal window to show hidden files in Finder:   
         **defaults write com.apple.finder AppleShowAllFiles YES**   
      * Go to your home folder and locate the .config folder.  It will show up in washed-out text (signifying that it is a hidden folder).
      * To hide the hidden folder again, use the following command:   
         **defaults write com.apple.finder AppleShowAllFiles NO**   

* EMsoft is now ready for use.  See the [Running EMsoft] (https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki/Running-EMsoft#test-to-make-sure-emsoft-works-independent-of-openxy) page on this wiki to learn how to use the software.