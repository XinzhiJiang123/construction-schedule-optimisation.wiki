Welcome to the construction-schedule-optimisation wiki!

This page gives an overview of:
- What's covered in this wiki
- What does each part of the tool do

***
# What's covered in this wiki

**1. Installation**

How to install/run the tool from your own computer.

**2. HowTo's**

A series of instruction on how to use the tool, with a real-life project step-by-step
 - HowTo part 1: Excel add-in
 - HowTo part 2: MATLAB executable programme
 - HowTo part 3: Excel macro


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

**Input: .ifc file (IFC4)**

**Ouput: a list of building component in .xlsx**


# Part 2: MATLAB standalone executable programme

![UI-tab1-2](https://user-images.githubusercontent.com/68220328/206001106-b33d3f6d-4613-4d8f-a9df-93c8c5c42e49.PNG)

**Input: lists of building component in .xlsx, database (for cost and duration data) in .xlsx, user preferences input via UI**

**Ouput: overview of optimisation result, (near-)optimal schedule in .xlsx**

# Part 3: Excel macro

**Input: (near-)optimal schedule in .xlsx**

**Ouput: the same schedule in .mpp**


## List of customisable settings

The software tool is designed in such a way that: (1) it is applicable to not only the case studies covered in this project, but more general cases; (2) the user is allowed to alter some problem settings according to their preferences. This implies customisable settings for:


### Processing the information from input files (component spreadsheet)

Convert the units into the ones required in the problem, if different length-related units (i.e. mm or m) are used in different projects.
    
Filter the components which are to be / not to be included when scheduling, by checking if their name or class contains user-specified terms, as not all components are needed in the final schedule. e.g. "keep/delete" components which contain the term "washer" in their "name/class". 
    
Modify material and class names into ones that are recognisable to the tool (so that the components can be mapped properly with the database), if different names are used in different projects. e.g. change material name from "beton" (\textit{concrete} in Dutch language) to "concrete". 
    


### Sequencing rules

Adjust the sequence of structural component (clusters) by class, by ranking the classes per desirable sequence.

Tighten or loosen the criteria for special spatial relations (SSR) and component size relations (CSR).
    

### Options for optimisation problem

Choose between a priori and a posteriori. For a priori: set weights of objectives. For a posteriori: set the number of points to check.
    
Change the termination criteria.  e.g. maximum running time.




