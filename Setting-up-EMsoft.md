1.##_**Download or compile the code**_
   a. Download the binary files: http://muri.materials.cmu.edu/?p=858  
   NOTE: There is also a link to an instruction manual towards the top of the page.

   OR download the code from GitHub: https://github.com/marcdegraef/EMsoft
2.##_**Download Additional Software**_
   a. XCode is the preferred text editing app (do not use the default "TextEdit").
     i. https://developer.apple.com/xcode/download/ 
   b. The HDF5 viewer allows you to edit and view the output '.h5' and '.xtal' files.
     i. http://www.hdfgroup.org/products/java/release/download.html
3.##_**Create Folder Structure**_
   a. Create two folders, each one under your user top directory.  Name the first "EMsoft" and the second "EMdata."

   Copy all of the downloaded or compiled code into the "EMsoft" folder.

   Inside EMdata, create a folder named XtalFolder.

   NOTE: EMsoft will contain all of the code required to run the programs.  EMdata will hold all of your output files and data performed by EMsoft.  The input files end with '.nml.'  The output files end with '.h5.'  The XtalFolder is where all of the '.xtal' (material crystal structure) files will be stored.
1.##_**Environment Variables**_
   a. json file:
     i. Open Terminal
     ii. Navigate to the EMsoft/bin folder using the following command, intersting the path to the folders created in Step 3a (see example in the figure below).
   **cd /Users/[USER]/[PATH]/[TO]/[EMSOFT]/EMsoft/bin**
     iii. In the Terminal window, type the following command to run the EMsoftinit program.  This creates the configuration file inside the "[home].config/EMsoft" folder.

       1. Follow the prompts to complete the file.  Below is a template preview:

   b. Finding the hidden [home].config folder
      i. Enter the following command in the Terminal window to show hidden files in Finder:
         **defaults write com.apple.finder AppleShowAllFiles YES**
      ii. Go to your home folder and locate the .config folder.  It will show up in washed-out text (signifying that it is a hidden folder)
      iii. To hide the hidden folder again, use the following command:
         **defaults write com.apple.finder AppleShowAllFiles NO**
   c. Path Variable
     i. Open text editor with admin privileges using the following command:
     **sudo nano /etc/paths**
     NOTE: You will need to have Admin privileges and will be prompted to enter the password for your account.
     ii. Add the following to the end of the file:
       **/Some/absolute/path/EMsoft/bin**
     Click ^X (control-X) then 'Y' then return to save it.

