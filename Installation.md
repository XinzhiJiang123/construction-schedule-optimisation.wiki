Notes: the following instructions are written for Windows system.

# Installation of the Excel add-in

Theoretically, a user can install an add-in in their own computer using Windows Installer (see documentation in [Deploying a VSTO Solution Using Windows Installer](https://learn.microsoft.com/en-us/visualstudio/vsto/deploying-a-vsto-solution-by-using-windows-installer?view=vs-2022)). That is however NOT done here, due to the time limit of this project. But that also allows you to modify and make your own script.

**Currently**, to test the Excel add-in in your own computer, you need to:

* have an installation of [Visual Studio](https://visualstudio.microsoft.com/downloads/) (e.g. Visual Studio 2022, 2019, etc.) in your computer, and have all necessary packages installed;
* create a Excel VSTO Add-in project of your own
* copy and paste my codes into proper places inside your project

That sounds like a lot of work, and it IS. Until I have time and figure out how to deploy/publish the add-in, the way how this part of code is shared now is perhaps one of the most inefficient ways in the world.

**BUT, you don't need to go through all that.** In fact, if you just want to give this software tool a try, you are very welcome to skip this part of the tool (the Excel add-in), and explore the rest of the tool using the sample Excel sheet provided. That leaves two options:

1. **Use the sample Excel sheet, and continue with the rest of the steps** (in this case, jump to the next section "_Install the MATLAB executable programme_").

2. **Go through all the works below**. Suggest to do it only if: (1) you really want to have a close look at the codes and to modify the codes, AND (2) you are confident that you have the skills to make it work, AND (3) you are confident that I have the skills to explain it clearly and that I have done so.

> Well, if you are really ready:

> ### What you'll need

> Visual Studio of course, and the following packages:

> * Xbim.Essentials, version 5.1.297
> * Xbim.Geometry, version 5.1.328

> You can refer to this [link](https://docs.xbim.net/) to install them from Package Manager within Visual Studio.

> _(Note: the packages mentioned above are not the latest ones, but they work. From experience, the latest ones don't always.)_

> ### After the environment is ready

> For directory reason, my project may not work in your computer if you open it directly. You'll need to create a project of your own. If it is your first time working with VSTO, Microsoft offers pretty easy-to-follow tutorials for creating your own Excel add-in, such as [Walkthrough: Create your first VSTO Add-in for Excel](https://learn.microsoft.com/en-us/visualstudio/vsto/walkthrough-creating-your-first-vsto-add-in-for-excel?view=vs-2022&tabs=csharp), or the recommended content at the end of that page.

> Then you can start copying-and-pasting the codes into your own project, part by part.

> Before you run the programme, remember to change the directory to the correct local ones.


# Install the MATLAB executable programme

**Good news**:

You DO NOT need to have a MATLAB account or subscription to use the MATLAB executable programme (for details, see 
[Create Standalone Application from MATLAB](https://nl.mathworks.com/help/compiler/create-and-install-a-standalone-application-from-matlab-code.html). 

**Better news**:

**Double-click the .exe file AND IT'S DONE!**

Please do go through the documentation though, before you actually use it. At the very least you should know what all those terms means, or how not to crash your computer by, say, running 1000 runs of 2 hr each.

_(Note 1: you may need to click "trust" the source in a window prompt. That is, if you do, of course.)_

_(Note 2: for installing in non-Windows systems, please refer to [Install Deployed Application](https://nl.mathworks.com/help/compiler/install-deployed-application.html))._




# Installation of the Excel macro

This one might be the easiest of all three:

**Step 1**: Download and open the Excel macro file (you may also need to "trust" it);

**Step 2**: Open VB Editor from the Excel workbook you want the macro to work on (the Editor can be opened from **Developer** tab in ribbon. If it's your first time using VBA, maybe you need to [Show the Developer Tab](https://support.microsoft.com/en-us/office/show-the-developer-tab-e1192344-5e56-4d45-931b-e5fd9bea2d45#:~:text=The%20Developer%20tab%20isn't,select%20the%20Developer%20check%20box.) first).

**Step 3**: Click Run and DONE.


Have fun!

***


Of course, for any questions or issues met during the installation, please (don't) feel free to open an issue or email amy.jxz@gmail.com.