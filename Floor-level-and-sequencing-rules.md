\chapter{Instruction: how to customise sequencing rules}
\label{appendix: Instruction: how to customise sequencing rules}

It is mentioned before that the software allows some room for customising sequencing rules:
\begin{itemize}
    \item Adjust the sequence of structural component (clusters) by class, by ranking the classes per desirable sequence.
    \item Tighten or loosen the criteria for special spatial relations (SSR) and component size relations (CSR).
\end{itemize}

How to do that is explained here.


# Identification of floor level

Floor level is one of the criteria when judging the precedence relations, e.g. columns in "floor 1 zone 1" should precede columns in "floor 2 zone 1". Ideally, the BIM file should contain floor level information, but that is sometimes either missing or inaccurate for some components. That calls for identification of floor level by rules. In this study, the identification of floor level is based on the minimum and maximum value of coordinates, in relation to the elevations of floors.

To judge which floor a building component is categorised to, the software tool should know:

* Elevations of all floor levels;
* Rules to judge the floor level of components in relation to floor elevations;
* If there is special cases where some components should be modified/judged separately.



## Step 1: Elevations of all floor levels

Elevations of all floor levels are input in in a list, starting with the ground floor level, as shown in Figure \ref{fig: UI-data/ElevationData}. These elevations are generally the top level of floor slabs (without considering floor finishes), though it may be adjusted (as will be explained in Step 2).

All units in this section are millimetre. 




## Step 2: Rules to judge the floor level of components

Most components do not just fall within two adjacent floor elevations specified, e.g. while floor 1 is between the elevation of 4100 and 8100 mm from Figure \ref{fig: UI-data/ElevationData}, a column may have a lower end at 4000 mm, yet it may still be a floor-1 column.

### General rules

This is generally dealt with by a set of rules (Figure \ref{fig: UI-data/FloorLevelOfStructuralCompo}). A new parameter $\Delta H$ is introduced, which acts as tolerance to the floor elevations $H_n$. 

* The illustrations on the left shows nine scenarios where components can be located in relation to $\Delta H$ and $H_n$;
* The button groups on the right is where the user tells the software tool which floor a component should be assigned to, for all nine scenarios.



_Example: in Case study 1, when $n=1$, $H_1$ = 4100 mm, $H_2$ = 8100 mm, $\Delta H$ = 300 mm. A column has its lower and upper end at 3240 and 7760 mm, which falls under scenario 3 in Figure \ref{fig: UI-data/FloorLevelOfStructuralCompo}. According to button group 3, this column is categorised into floor $(n+1)$, that is, the second floor._





### Special cases

Some components are exceptions to the general rules, e.g. a very tall wall may extend from the ground floor to the second floor. It may be categorised into the second floor under the general rules, but actually we may want to categorise it into the ground floor (to build earlier than other components).

Such special cases can be specified in the lower half of Figure \ref{fig: UI-data/FloorLevelOfStructuralCompo}. Two special cases can be specified, by choosing the component class (the available classes are automatically updated in the dropdown list) and the ranges of the elevations of the lower and upper ends.



_Example: in Case study 1, some walls have the lower and upper ends at the elevation of -80 and 11800 mm. We would like to make it floor 0. Thus in the bottom of Figure \ref{fig: UI-data/FloorLevelOfStructuralCompo} we ask the tool to put "wall" components which have lower ends between [-1000, 1000] and upper ends between [10000, $\infty$) into floor level "0"._






% ///////////////////////////////////////////////////////////////////////
% ///////////////////////////////////////////////////////////////////////
% ///////////////////////////////////////////////////////////////////////
\section{How to customise sequencing rules}

Similar to the floor level identification, no one single set of rules is enough to properly sequence all the components. Two sets of sequencing rules can be specified: one for components within one floor level, and one for special case on the whole building.

% ///////////////////////////////////////////////////////////////////////
\subsubsection*{General rules}


The general sequencing rules are specified, by selecting component classes in desirable sequence from the dropdown lists in Figure \ref{fig: UI-seqRule/seq-withinFloorLevel}. For the structural system, the user should also tell the tool if a class is an "essential" structural class (more explanation in Chapter \ref{section: Activity sequencing rules} on activity sequencing rules).

\leftskip=1cm \rightskip=1cm

{\color{gray}
\textit{Example: the sequencing rules for the structural system in Case study 1 is shown in Figure \ref{fig: UI-seqRule/seq-withinFloorLevel}. It tells the tool:
\begin{itemize}
    \item Within the same floor level and zone, the sequence should be: column -> beam -> slab -> wall;
    \item Within the same vertical zone, all columns, beams, and slabs in floor $n$ should be finished, before components in floor $(n+1)$ can start;
    \item Within the same vertical zone, walls in floor $n$ do not need to be finished, before components in floor $(n+1)$ can start.
\end{itemize}
}}






