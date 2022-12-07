Part 2 of the software tool is a MATLAB standalone executable programme. It's the key part of the software and serves lots of the functionalities (that's why we have multiple HowTo pages for part 2).

An overview of what the MATLAB programme does:

* Take in component info and map them with the database (**HowTo part2-1**)
* Take project-specific preference from the user (**HowTo part2-2**)
* Formulate, solve and display the result of the MOO problem
* Write the schedule into Excel 

By now, we should have got **component info** in spreadsheets in probably two .xlsx files (one for structural, one for MEP) from part 1 (the Excel add-in). In this **HowTo part2-1**, we'll look at how to import that component info into the programme, and how to prepare them for the optimisation problem.

# Import component files

![UI-tab1](https://user-images.githubusercontent.com/68220328/206232194-15064ae3-934c-4488-bf5c-f2cb41bbccc0.PNG)


Convert the units into the ones required in the problem, if different length-related units (i.e. mm or m) are used in different projects.

Filter the components which are to be / not to be included when scheduling, by checking if their name or class contains user-specified terms, as not all components are needed in the final schedule.
e.g. "keep/delete" components which contain the term "washer" in their "name/class".

Modify material and class names into ones that are recognisable to the tool (so that the components can be mapped properly with the database), if different names are used in different projects.
e.g. change material name from "beton" (\textit{concrete} in Dutch language) to "concrete".