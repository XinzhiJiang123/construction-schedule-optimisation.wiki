This series of pages under "**HowTo**" walks you through how to use the tool, using a real-life project case: we'll start with **two IFC files of the case and a sample database**, and, at the end of this series, we'll have **an optimised schedule in Microsoft Excel, or Project** (which is ready to be coupled with the 3D model).

The real-life case is [HoutWerk](https://www.woodybuildingconcepts.nl/projecten/nieuwbouw-houtwerk-utrecht/), a multi-storey building in Utrecht, the Netherlands. Hearty thanks to [Hercuton](https://www.hercuton.com/) (part of [Janssen de Jong Groep](https://www.jajo.com/)) for providing the files and support!
![12336](https://user-images.githubusercontent.com/68220328/207076366-f8c6163d-95fd-4b63-b785-45d81f119291.PNG)

This page gives a high-level overview of the in- and outputs of each part of the tool, and the outline of the "**HowTo**" series.

Aside from the tool itself, the files we need (under the folder **case**):
1. Two .ifc files, one for the building structure, one for the mechanical system
2. One sample database file

We now start with Part 1 of the tool.

# Part 1: Excel add-in

Part 1 of the tool --- Excel add-in -- works.

Please note: This page explains how the add-in works in my computer, or, in your computer should you choose to replicate the add-in yourself. Currently, this add-in cannot be directly used in your computer. You are welcome to choose one of the alternatives, such as skipping this part and using directly the sample output files in the rest of the tool, or, creating your own add-in and copying and modifying this part of code yourself. For more explanations please see the installation guide.


# Part 2: MATLAB standalone executable programme

Part 2 of the software tool is a MATLAB standalone executable programme. It's the key part of the software and serves lots of the functionalities (that's why we have multiple HowTo pages for part 2).

An overview of what the MATLAB programme does:

* Take in component info and map them with the database (**HowTo part2-1**)
* Take project-specific preference from the user (**HowTo part2-2**)
* Formulate, solve and display the result of the MOO problem (**HowTo part2-3**)
* Write the schedule into Excel (**HowTo part2-3**)

By now, we should have got **component info** in spreadsheets in probably two .xlsx files (one for structural, one for MEP) from part 1 (the Excel add-in). In this **HowTo part2-1**, we'll look at how to import that component info into the programme, and how to prepare them for the optimisation problem.


# Part 3: Excel macro

So far we've got a (near-)optimal schedule written in .xlsx, from the last click in the MATLAB programme.

A schedule in .xlsx is not so useful -- many 4D BIM applications don't accept .xlsx as input format (or perhaps they need a bit more work with the file). Some other file formats are more inter-operable, if they are exported from applications designated for the purpose of project management/planning. XML file from Mircosoft Project or Primavera, for example.

This work chooses Mircosoft Project. Here, part 3 of the software tool -- an Excel macro workbook -- is going to look at the schedule .xlsx, create a new Microsoft Project file for you, create the extra columns needed there, and write all the information into the file accordingly.

Everything at one click of button.

Now, as this is the final step, let's see what's to happen after this point. You are encouraged to use it for 4D BIM --- add the scheduling information as an extra layer in your BIM model to assist visualisation, communication and decision-making. At the very least you can have a visualisation of construction sequence right?

To do that, you need a platform/application, where you can import your BIM model, import your schedule, and couple these two by some rules, e.g. a match in component ID like GUID or the uniquely written ones from part 1 of the tool. Component IDs are of course already included in the output schedule of part 3, in custom fields.