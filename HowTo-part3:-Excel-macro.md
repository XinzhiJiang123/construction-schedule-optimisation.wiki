# Overview

**Input**

(Near-)optimal schedule in .xlsx, which is the end product of part 2 of the tool

**Output**

The same schedule in MS Project .mpp file

**Pre-requisite**

* Microsoft Excel pre-installed
* Microsoft Project pre-installed


# How to use it

**Step 1:**

Open the .xlsm workbook, and check if you have a tab **Developer** in your Excel. This tab is not shown by default.

If you do not see it, follow the instruction on [Show the Developer tab]( https://support.microsoft.com/en-us/office/show-the-developer-tab-e1192344-5e56-4d45-931b-e5fd9bea2d45#:~:text=On%20the%20File%20tab%2C%20go,select%20the%20Developer%20check%20box.).

You may need to click **enable macro**, depending on your security settings.

**Step 2:**

Click **Visual Basic** in the **Developer** tab to open VB Editor (circled in red on the _left_ of the screenshot).

![Excel2Project](https://user-images.githubusercontent.com/68220328/206023403-74cf5b99-bd42-4883-8dd4-8d1e8232cab8.png)

**Step 3:**

Open the .xlsx file containing the schedule you want to write into .mpp file.

**Step 4:**

Click **Run sub/user form** in VB Editor to run the macro (circled in red on the _right_ of the screenshot).

It should automatically open MS Project and write the schedule into the Project file. The columns in .mpp file to be written includes and are not limited to: **task name, duration, start, finish, custom fields.**
