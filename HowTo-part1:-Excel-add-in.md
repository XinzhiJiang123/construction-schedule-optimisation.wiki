This page introduces how part 1 of the tool --- Excel add-in -- works.


**Please note**: This page explains how the add-in works in my computer, or, in your computer should you choose to replicate the add-in yourself. Currently, this add-in cannot be directly used in your computer. You are welcome to choose one of the alternatives, such as skipping this part and using directly the sample output files in the rest of the tool, or, creating your own add-in and copying and modifying this part of code yourself. For more explanations please see the installation guide.


![UI-ExcelAddIn](https://user-images.githubusercontent.com/68220328/206193601-f1585202-f028-41b2-bf8e-fa30aa12f234.PNG)

# Overview

## Button: **Read IFC** and **Read IFC (MEP)**

**Input**

An .ifc file, structural or MEP (currently for FlowSegments and FlowFittings only)

(You can process both structural and MEP files with it, but one file at a time.)

**Output**

Building component information in an .xlsx spreadsheet

## Button: **Get floor level**

**Input**

An .ifc file, structural

**Output**

Elevations of each floor level, written to the bottom of the current .xlsx spreadsheet

## Button: **Write compo index into IFC**

**Input**

An .ifc file, MEP (currently for FlowSegments and FlowFittings only)

**Output**

A new .ifc file, with a 5-digit component index added to each component as custom property


# How to use

**Step 1**

Check and update, if necessary:
1. the directory of your .ifc file
2. component classes you wish to extract (see Note 1)

**Step 2**

Click **Build**. That opens an instance of Excel. You can find all buttons in a new ribbon. Then you can click whichever button you want.

## Notes

**Note 1:**

The script extract information on components that fall into the following classes:
* Structural: IfcColumn, IfcBuildingElementProxy
* MEP: IfcFlowSegments, IfcFlowFitting

The code blocks are similar for all classes, so more classes can be easily added by simply copying-and-pasting the code blocks and changing the names of the class or interface (you can refer to the documentation of Xbim for what names you can choose, e.g. [Interface IIfcColumn](https://docs.xbim.net/XbimDocs/documentation/Xbim.Ifc4/Xbim.Ifc4.Interfaces.IIfcColumn.html), [Class IfcColumn](https://docs.xbim.net/XbimDocs/documentation/Xbim.Ifc4/Xbim.Ifc4.SharedBldgElements.IfcColumn.html)).

**Note 2:**

This add-in processes .ifc files in IFC4 schema, and not IFC2x3. Most syntaxes are the same in processing IFC2x3 and IFC4, but some are different and should be changed to make it work for IFC2x3.