Part 2 of the software tool allows some room for customising sequencing rules, such as:

* Adjusting the sequence of structural component (clusters) by class, by ranking the classes per desirable sequence.
* Tightening or loosening the criteria for special spatial relations (SSR) and component size relations (CSR).

(For explanation on the terms used here, or the principle behind the sequencing rules, please refer to **the thesis report**.)

How to customise the sequencing rules will be explained here.

But before that, we need to look at how the floor level is identified for each components, as that will directly affect the sequence.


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

_Example: in Case study 1, some walls have the lower and upper ends at the elevation of -80 and 11800 mm. We would like to make it floor 0. Thus we ask the tool to put "wall" components which have lower ends between [-1000, 1000] and upper ends between [10000, $\infty$) into floor level "0"._



# How to customise sequencing rules

Similar to the floor level identification, no one single set of rules is enough to properly sequence everything. Two sets of sequencing rules can be specified: one for components within one floor level, and one for special case on the whole building.

![UI-tab3](https://user-images.githubusercontent.com/68220328/206210986-ea0b4185-80e9-4c94-ac61-a8dd146e1217.PNG)

### General rules

_(In the upper half of the screenshoot)_

You can set general sequencing rules by selecting component classes in desirable sequence from the dropdown lists. For the structural system, you should also tell the tool if a class is an "essential" structural class (more explanation in the thesis report).

_Example: the rules in the screenshot above tell the tool:_

*_Within the same floor level and zone, the sequence should be: column -> beam -> slab -> wall;_
*_Within the same vertical zone, all columns, beams, and slabs in floor $n$ should be finished, before components in floor $(n+1)$ can start;_
*_Within the same vertical zone, walls in floor $n$ do not need to be finished, before components in floor $(n+1)$ can start._


### Special case 

_(In the lower half of the screenshoot)_

One special case can be set. 




