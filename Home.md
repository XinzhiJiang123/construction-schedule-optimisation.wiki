Welcome to the construction-schedule-optimisation wiki!

This page gives an overview of:
- What's covered in this wiki
- What does each part of the tool do

***
# What's covered in this wiki

**1. Installation**

- How to install/run the tool from your own computer.

**2. HowTo's**

A series of step-by-step instruction on how to use the tool, with a real-life project:
 - HowTo part 1: Excel add-in
 - HowTo part 2: MATLAB executable programme
 - HowTo part 3: Excel macro

**3. Notes**
- Limitations

***
# What does each part of the tool do

## Overview of the workflow
![Overview](https://user-images.githubusercontent.com/68220328/207480310-46e2e739-784e-4f76-9a67-67ca8b873855.PNG)

The software implementation in this study consists of the following three parts:

**1. An Excel add-in**, to read component information from BIM (.ifc) file into Excel spreadsheet

**2. A MATLAB standalone executable programme**, to: 
* Map the components with their activity, duration, cost and resource data in the database;
* Formulate, solve and display the result of the MOO problem, after taking user inputs;
* Write the schedule into Excel.

**3. An Excel macro** , to write the schedule from Excel spreadsheet into Project (.mpp) file.

## Part 1: Excel add-in

![UI-ExcelAddIn](https://user-images.githubusercontent.com/68220328/206000352-ff9906c5-abe0-4c72-a977-e63ddc1875aa.PNG)

**Input:** .ifc file (IFC4)

**Ouput:** a list of building component in .xlsx


## Part 2: MATLAB standalone executable programme

![matlab start page](https://user-images.githubusercontent.com/68220328/208426831-0894cb8d-0875-4ab4-8e68-e18195366b13.PNG)

**Input:** lists of building component in .xlsx, database (for cost and duration data) in .xlsx, user preferences input via UI

**Ouput:** overview of optimisation result, (near-)optimal schedule in .xlsx


## Part 3: Excel macro

**Input:** (near-)optimal schedule in .xlsx

**Ouput:** the same schedule in .mpp





