After **HowTo part 2.1**, we have already imported the component files into the MATLAB programme, and prepared the data for further steps. Now we can start working with them.

So, what do we need, to produce a schedule for those components?

**---> Their precedence**! That is, which **components**, or **component groups** (after we group some of them together), should be built first, and which ones should come after.

Of course we don't want to find all precedence relations manually by ourselves. To let the programme to find them for us, we can use **rules**: we tell the programme which components should come before which, if a specific scenario occurs. Here we call them **sequencing rules**. In this project, they are based on 
* **component class**
* **floor level**
* **zone\* number**
* **and sometimes, some special spatial and size relations.**

In this page, how to set the sequencing rules via the UI will be explained.

But before that, we need to look at how the floor level is identified for each components, as that will directly affect the sequence.

> A new term -- what is a "zone number", or **zone**? Well, they are working spaces a building is divided into during construction, to facilitate parallel working and reduce idleness of resources and space. They can largely reduce the project total duration without huge cost implications. Please, refer to the thesis report for the concept.

# Identification of floor level

Floor level is one of the criteria when judging the precedence relations, e.g. columns in "floor 1 zone 1" should precede columns in "floor 2 zone 1". Ideally, the BIM file should contain floor level information, but that is sometimes either missing or inaccurate for some components. That calls for identification of floor level by rules. In this study, the identification of floor level is based on the minimum and maximum value of coordinates, in relation to the elevations of floors.

To judge which floor a building component is categorised to, the software tool should know:

* Elevations of all floor levels;
* Rules to judge the floor level of components in relation to floor elevations;
* If there is special cases where some components should be modified/judged separately.

## Step 1: Elevations of all floor levels

To start, please input elevations of all floor levels in a list, starting with the ground floor level. You can find the elevations by using the button **Get floor level** in part 1, or in some other ways by yourself. These elevations are generally the top level of floor slabs (without considering floor finishes), though it may be adjusted (as will be explained in the next step).

All units of length in this section are mm.

![ElevationData](https://user-images.githubusercontent.com/68220328/205639247-22bce9bf-2600-4899-b0f1-a7ce75952c78.PNG)


## Step 2: Rules to judge the floor level of components

Unfortunately most components do not just fall within two adjacent floor elevations specified, e.g. while floor 1 is between the elevation of 4100 and 8100 mm, a column may have a lower end at 4000 mm, yet it may still be a floor-1 column. This can be handled by a set of general rules, plus some special rules if needed.

![FloorLevelOfStructuralCompo](https://user-images.githubusercontent.com/68220328/205639581-611ae246-6a45-4428-8d08-da19c038a9aa.PNG)

### General rules

_(In the upper half of the screenshoot)_

A new parameter $\Delta H$ is introduced, which acts as tolerance to the floor elevations $H_n$. 

* The illustrations on the left shows nine scenarios where components can be located in relation to $\Delta H$ and $H_n$;
* The button groups on the right is where you tell the tool which floor a component should be assigned to, for all nine scenarios.

_Example: in Case study 1, when $n=1$, $H_1$ = 4100 mm, $H_2$ = 8100 mm, $\Delta H$ = 300 mm. A column has its lower and upper end at 3240 and 7760 mm, which falls under scenario 3. According to button group 3, this column is then categorised into floor $(n+1)$, that is, the second floor._

### Special cases

_(In the lower half of the screenshoot)_

Some components are exceptions to the general rules, e.g. a very tall wall may extend from the ground floor to the second floor. It may be categorised into the second floor under the general rules, but actually we may want to categorise it into the ground floor (to build earlier than other components).

Two special cases can be specified, by choosing the component class (the available classes are automatically updated in the dropdown list) and the ranges of the elevations of the lower and upper ends.

_Example: in Case study 1, some walls have the lower and upper ends at the elevation of -80 and 11800 mm. We would like to make it floor 0. Thus we ask the tool to put "wall" components which have lower ends between [-1000, 1000] and upper ends between [10000, inf) into floor level "0"._



# How to set sequencing rules - structural

Similar to the floor level identification, no one single set of rules is enough to properly sequence everything. Two sets of sequencing rules can be specified: one for components within one floor level, and one for special case on the whole building.

![UI-tab3](https://user-images.githubusercontent.com/68220328/206210986-ea0b4185-80e9-4c94-ac61-a8dd146e1217.PNG)

### General rules

_(In the upper half of the screenshoot)_

You can set general sequencing rules by selecting component classes in desirable sequence from the dropdown lists. For the structural system, you should also tell the tool if a class is an "essential" structural class (more explanation in the thesis report).

_Example: the rules in the screenshot above tell the tool:_

* _Within the same floor level and zone, the sequence should be: column -> beam -> slab -> wall;_
* _Within the same vertical zone, all columns, beams, and slabs in floor $n$ should be finished, before components in floor $(n+1)$ can start;_
* _Within the same vertical zone, walls in floor $n$ do not need to be finished, before components in floor $(n+1)$ can start._


### Special case 

_(In the lower half of the screenshoot)_

One special case can be set. It looks pretty similar to the syntax used when we specify special cases for floor level identification, so (hopefully) that should be self-explanatory.



# How to set sequencing rules - MEP

Unlike the sequencing rules for the structural system, the rules for MEP systems are much simpler to be set in the UI -- only a few numbers (though they are much more complicated to be implemented behind the interface -- see the thesis report).

There are only several numbers you need to set in the UI below. These numbers helps the programme to judge under what circumstances two components are so close to each other, or have so much differences in size, that we need to / prefer to establish a precedence relation between them to maintain constructability. These circumstances can be "loosened" or "tightened", of course; that is done by changing the numbers in the UI.

![seq-mepSSRCSR](https://user-images.githubusercontent.com/68220328/206270487-74056cfc-499f-4743-b570-16671f4abe19.PNG)

> Again, for explanation on special spatial relations (SSR), component size relations (CSR), or the principle behind the sequencing rules, surely you already know where to go -- **the thesis report**.
