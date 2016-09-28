###Installing OpenXY using GitHub Cloning (Recommended)
This approach will require the user to set up a GibHub account and install Git (or GitHub) on their computer. This approach is recommended so that the user will get automatically notified when new changes have been made, and makes receiving these changes extremely easy. For anyone interested in becoming a co-developer on the project, this approach is required.

1. Set up a GitHub Account ([GitHub Login](https://github.com/))
2. Download and Install GitHub GUI (recommended) ([GitHub for Windows](https://windows.github.com/), [GitHub for Mac](https://mac.github.com/)) or Git command-line language ([Git for Windows](http://git-scm.com/download/windows), [Git for Mac](http://git-scm.com/download/mac))
3. Sign into GitHub or set up user info in Git ([Git Initial Setup Guide](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup))
4. Navigate to OpenXY on GitHub ([link to OpenXY](https://github.com/BYU-MicrostructureOfMaterials/OpenXY))
5. Select "Clone in Desktop" button if using GitHub GUI, or enter `git clone https://github.com/BYU-MicrostructureOfMaterials/OpenXY.git` into command line.
6. OpenXY includes the quaternion repository as a submodule. To include the quaternion repository open a command terminal and run the following commands in the root directory:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`git submodule init`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`git submodule update`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Or run the clone command in step 5 with the recursive option:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`git clone -recursive https://github.com/BYU-MicrostructureOfMaterials/OpenXY.git`

7. Open MainGUI.m in Matlab and change the Matlab working directory to point to the \Code folder (prompt will appear the code is run). For system requirements click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki#system-requirements).

To request write-permission:

1. Star OpenXY on GitHub.com
2. Send an email request to byuopenxy@gmail.com (include your GitHub ID)


###Installing without GitHub
1. Navigate to OpenXY on GitHub ([link to OpenXY](https://github.com/BYU-MicrostructureOfMaterials/OpenXY))
2. Select "Download ZIP" button. Extract folder contents onto computer.
3. Open MainGUI.m in Matlab and change the Matlab working directory to point to the \Code folder (prompt will appear when the code is run) For system requirements click [here](https://github.com/BYU-MicrostructureOfMaterials/OpenXY/wiki#system-requirements).