# Overview

Part 2 of the software tool is a MATLAB standalone executable programme. It's the key part of the software and serves lots of the functionalities (that's why we have multiple HowTo pages for part 2).

An overview of what the MATLAB programme does:

* Take in component info and map them with the database (**HowTo part2-1**)
* Take project-specific preference from the user (**HowTo part2-2**)
* Formulate, solve and display the result of the MOO problem
* Write the schedule into Excel 

By now, we should have got **component info** in spreadsheets in probably two .xlsx files (one for structural, one for MEP) from part 1 (the Excel add-in). In this **HowTo part2-1**, we'll look at how to import that component info into the programme, and how to prepare them for the optimisation problem.

# Import and process component files

Under the tab **Input files** / **Structural compo**, paste the correct directory to your component file (as below), and click **Read file**. The speadsheet should be shown as a table. 

![UI-tab1](https://user-images.githubusercontent.com/68220328/206232194-15064ae3-934c-4488-bf5c-f2cb41bbccc0.PNG)

In the lower half of the UI you may see **Further process the structual compo list**, and several tabs of options. That is because the component list is very likely not ready to be used directly, and should be processed before moving on to the next step.

The options include:

**1. Unit conversion**: convert the units into the ones required in the problem, if different length-related units (i.e. mm or m) are used in different projects (_see screenshot above_).

**2. Filtering compo**: filter the components which are to be / not to be included when scheduling, by checking if their name or class contains user-specified terms, as not all components are needed in the final schedule (_see below_).

e.g. "keep/delete" components which contain the term "washer" in their "name/class".
![keepDiscardCompo](https://user-images.githubusercontent.com/68220328/206238869-59682ada-aafd-431d-9d79-08d8dbe8ed2a.PNG)

**3. Update class names**: modify class names into ones that are recognisable to the tool (so that the components can be mapped properly with the database) (_see below_).
![updateClassNames](https://user-images.githubusercontent.com/68220328/206238926-cc16f207-29e1-4dc3-866c-6ba78fcf6016.PNG)

**4. Update material names**: modify material names into ones that are recognisable to the tool (_see below_).

e.g. change material name from "beton" (_concrete_ in Dutch language) to "concrete".
![updateMaterialNames](https://user-images.githubusercontent.com/68220328/206238950-71366cba-aa48-4c7f-b6af-586f660ea8d8.PNG)

MEP component info can be imported and processed in the same manner.

# Import databse file

That is also done very similarly: under the tab **Input files** / **Structural & MEP database**, paste the correct directory to your database file (as below), and click **Read file**.