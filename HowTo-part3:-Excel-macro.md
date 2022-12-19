So far we've got a (near-)optimal schedule written in .xlsx, from the last click in the MATLAB programme.

A schedule in .xlsx is not so useful -- many 4D BIM applications don't accept .xlsx as input format (or perhaps they need a bit more work with the file). Some other file formats are more inter-operable, if they are exported from applications designated for the purpose of project management/planning. XML file from Mircosoft Project or Primavera, for example.

This work chooses **Mircosoft Project**. Here, part 3 of the software tool -- an Excel macro workbook -- is going to look at the schedule .xlsx, **create a new Microsoft Project file for you, create the extra columns needed there, and write all the information into the file accordingly**.

**Everything at one click of button.**

Now, as this is the final step, let's see what's to happen after this point. You are encouraged to use it for **4D BIM** --- add the scheduling information as an extra layer in your BIM model to assist visualisation, communication and decision-making. At the very least you can have a visualisation of construction sequence right? 

To do that, you need a platform/application, where you can import your BIM model, import your schedule, and couple these two by some rules, e.g. a match in component ID like GUID or the uniquely written ones from part 1 of the tool. Component IDs are of course already included in the output schedule of part 3, in custom fields.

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

Change the date in the script to the correct project starting date (screenshot below).
![excel macro change date](https://user-images.githubusercontent.com/68220328/208499988-31730056-7fb2-4859-9998-ffa92e7bd81f.PNG)

**Step 4:**

Open the .xlsx file containing the schedule you want to write into .mpp file.

**Step 5:**

Click **Run sub/user form** in VB Editor to run the macro (circled in red on the _right_ of the screenshot). Now sit back and watch it dance.

It should automatically open MS Project and write the schedule into the Project file. The columns in .mpp file to be written includes and are not limited to: **task name, duration, start, finish, custom fields.**

(a hidden) **Step 6:**

Save the file (of course).
