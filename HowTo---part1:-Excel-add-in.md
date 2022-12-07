This page introduces how part 1 of the tool --- Excel add-in -- works.



Please note: currently, this add-in cannot be directly used in your computer. You are welcome to choose one of the alternatives, such as skipping this part and using directly the sample output files in the rest of the tool, or, creating your own add-in and copying and modifying this part of code yourself. For more expalnations please see  .

This page explains how the add-in works in my computer, or, in your computer should you choose to replicate the add-in yourself.

![UI-ExcelAddIn](https://user-images.githubusercontent.com/68220328/206193601-f1585202-f028-41b2-bf8e-fa30aa12f234.PNG)

# Overview

## Button **Read IFC** and **Read IFC (MEP)**

**Input**

An .ifc file, structural or MEP (currently for FlowSegments and FlowFittings only)

(You can process both structural and MEP files with it, but one file at a time.)

**Output**

Building component information in an .xlsx spreadsheet

## Button **Get floor level**

**Input**

An .ifc file, structural

**Output**

Elevations of each floor level, written to the bottom of the current .xlsx spreadsheet

## Button **Write compo index into IFC**

**Input**

An .ifc file, MEP (currently for FlowSegments and FlowFittings only)

**Output**

A new .ifc file, with a 5-digit component index added to each component as custom property


# How to use

Run the add-in. (More specifically, click **Build** from Visual Studio. That opens an instance of Excel).You can find all buttons in a new ribbon. Then you can click whichever button you want.