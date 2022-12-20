# List of customisable settings

The software tool is designed in such a way that: (1) it is applicable to not only the case studies covered in this project, but more general cases; (2) the user is allowed to alter some problem settings according to their preferences. This implies customisable settings for:


### Processing the information from input files (component spreadsheet)

- Convert the units into the ones required in the problem, if different length-related units (i.e. mm or m) are used in different projects.
    
- Filter the components which are to be / not to be included when scheduling, by checking if their name or class contains user-specified terms, as not all components are needed in the final schedule. e.g. "keep/delete" components which contain the term "washer" in their "name/class". 
    
- Modify material and class names into ones that are recognisable to the tool (so that the components can be mapped properly with the database), if different names are used in different projects. e.g. change material name from "beton" (_concrete_ in Dutch language) to "concrete". 
    


### Sequencing rules

- Adjust the sequence of structural component (clusters) by class, by ranking the classes per desirable sequence.

- Tighten or loosen the criteria for special spatial relations (SSR) and component size relations (CSR).
    

### Options for optimisation problem

- Choose between a priori and a posteriori. For a priori: set weights of objectives. For a posteriori: set the number of points to check.
    
- Change the termination criteria.  e.g. maximum running time.


# limitations

Due to the time limit of the project, the following functions in part 2 (MATLAB executable progamme) are NOT implemented or sufficiently tested:

1. Under tab **`Results`**: ploting of time-cost trade-off for a posteriori method

2. Under tab **`Preferences`**: setting on construction sequence **`Construction starting from which corner`** and **`then along which axis first`**

3. Under tab **`Seq rules`**: checkbox **`Check length before area`**