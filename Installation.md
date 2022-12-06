Notes: the following instructions are written for Windows system.

# Installation of the Excel add-in

Theoretically, a user can install an add-in in their own computer using Windows Installer (see documentation in [Deploying a VSTO Solution Using Windows Installer](https://learn.microsoft.com/en-us/visualstudio/vsto/deploying-a-vsto-solution-by-using-windows-installer?view=vs-2022)). That is however NOT done here, due to the time limit of this project. But that also allows you to modify and make your own script.

Instead, to test the Excel add-in in your own computer, you need to:

* have an installation of [Visual Studio](https://visualstudio.microsoft.com/downloads/) (e.g. Visual Studio 2022, 2019, etc.) in your computer, and have all necessary packages installed;
* create a Excel VSTO Add-in project of your own
* copy and paste my codes into proper places inside your project

You don't need to go through all that. In fact you are very welcome to not 

### What you'll need

Also, the following packages are required:

* Xbim.Essentials, version 5.1.297
* Xbim.Geometry, version 5.1.328

You can refer to this [link](https://docs.xbim.net/) to install them from Package Manager within Visual Studio.

_(Note: the packages mentioned above are not the latest ones... but they work. From experience, the latest ones do not always work.)_

### After the environment is ready

For directory reason, you'll need to create a project of your own. VS offers nice and clear tutorials for creating your own Excel add-in.

Then you can start copying-and-pasting the codes into your own project.




Before you run the programme, remember to change the directory to the correct local ones.


# Installation of the MATLAB executable programme

**Good news**: you don't need to have a MATLAB account or subscription to use the MATLAB executable programme (for details, see 
[Create Standalone Application from MATLAB](https://nl.mathworks.com/help/compiler/create-and-install-a-standalone-application-from-matlab-code.html). 

**Better news**: double-click the .exe file, and you are all set!

_(Note 1: you may need to click "trust" the source in a window prompt. That is, if you do, of course.)_

_(Note 2: for non-Windows systems, please refer to [Install Deployed Application](https://nl.mathworks.com/help/compiler/install-deployed-application.html))._




# Installation of the Excel macro

This one might be the easiest of all three:

**Step 1**: Download (and open) the Excel macro file;

**Step 2**: Open VB Editor from the Excel workbook you want the macro to work on (the Editor can be opened from **Developer** in ribbon).

**Step 3**: Click Run...!


For questions or issues met during the installation, please open an issue.