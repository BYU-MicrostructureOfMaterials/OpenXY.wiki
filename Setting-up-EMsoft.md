##_**Download or compile the code**_
   * Download the binary files: http://muri.materials.cmu.edu/?p=858  
   NOTE: There is also a link to an instruction manual towards the top of the page.   

***   

![EMsoft website](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/website.png)   

***

   OR download the code from GitHub: https://github.com/marcdegraef/EMsoft
##_**Download Additional Software**_
   * XCode is the preferred text editing app (do not use the default "TextEdit").
     * https://developer.apple.com/xcode/download/ 
   * The HDF5 viewer allows you to edit and view the output '.h5' and '.xtal' files.
     * http://www.hdfgroup.org/products/java/release/download.html   

##_**Create Folder Structure**_   
   * Create two folders, each one under your user top directory.  Name the first "EMsoft" and the second "EMdata."   

***

![EMsoft outer folder](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/EMsoft_outer_Folder_copy.png)   

***

   Copy all of the downloaded or compiled code into the "EMsoft" folder.   

***

![EMsoft folder](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/EMsoft_Folder_copy.png) 

***
  
   Inside EMdata, create a folder named XtalFolder.   

***

![EMdata folder](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/EMdata_folder_copy.png)   

***

   NOTE: EMsoft will contain all of the code required to run the programs.  EMdata will hold all of your output files and data performed by EMsoft.  The input files end with '.nml.'  The output files end with '.h5.'  The XtalFolder is where all of the '.xtal' (material crystal structure) files will be stored.
##_**Environment Variables**_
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

   * Finding the hidden [home].config folder
      * Enter the following command in the Terminal window to show hidden files in Finder:   
         **defaults write com.apple.finder AppleShowAllFiles YES**   
      * Go to your home folder and locate the .config folder.  It will show up in washed-out text (signifying that it is a hidden folder).
      * To hide the hidden folder again, use the following command:   
         **defaults write com.apple.finder AppleShowAllFiles NO**   
   * Path Variable
     * Open text editor with admin privileges using the following command:   
     **sudo nano /etc/paths**   
     NOTE: You will need to have Admin privileges and will be prompted to enter the password for your account.
     * Add the following to the end of the file:   
       **/Some/absolute/path/EMsoft/bin**   
     * Click ^X (control-X) then 'Y' then return to save it.

***

![etc_path](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/etc_path.png)   

***

##_**Use EMsoft with OpenXY**_   
   * Create the Monte Carlo Simulation and Master Pattern before using OpenXY.   
   * How to enable EMsoft (create and use dynamic simulations) while using OpenXY   
    * Run MainGUI, click on the material drop down menu on the right side and select your material from the list.   

***

![Select_Material](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/Select_Material.png)

***
   
   * Also in MainGUI, click on the Settings drop down menu
   * Click on Advanced Settings, and in the top drop down menu called 'Reference Image Type', select 'Simulated-Dyanmic'.  At the bottom of the menu, click 'Save & Close'.

***

![OpenXY](https://raw.githubusercontent.com/BYU-MicrostructureOfMaterials/OpenXY/master/Documentation/OpenXY.png)

***

