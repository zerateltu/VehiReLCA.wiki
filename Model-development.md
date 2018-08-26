### List of modules and [current status]
1. Data_parsing_MOD: a data parsing module [_Done, wait for final check_]
2. MFA_MOD: generates number of vehicles (demand and retirement) of each type for a given span of years [_Done, wait for final check_]
3. EoL_MOD: calculates the amount of scrap alloys that can be used for closed-loop recycling [_Done, wait for final check_]
4. LCA_MOD: calculates the energy and GHG emissions of the vehicle life cycle (excluding use phase) [_Done, wait for final check_]
5. Visualization_MOD: generates plots of the LCA results [_Done, wait for final check_]
6. Wrapper_MOD: a wrapper that runs all modules by a given execution configuration [_Not started_]

### List of helper functions and [current status]
* 1(a) Metal_data_parsing: parses parsing input data [_Done, wait for final check_]
* 3(a) Dismantling: calculates the mass of dismantled vehicle components [_Done, wait for final check_]
* 3(b) Shredding: calculates the mass and alloying element concentration of shredded components and car hulk [_Done, wait for final check_]
* 3(c) Sorting_and_remelting: 1) determines the mix of shredded scraps from different metal groups; 2) forms intermediate scrap alloy by metal groups [_Done, wait for final check_]
* 3(d) Blending: calculates the virgin bulk metal and alloying elements needed for blending the intermediate scraps to required specifications [_Done, wait for final check_]

### Data_parsing_MOD
This module calls "Metal_data_parsing" function to parse the input data of 

### MFA_MOD
This module uses an exogenous variable to input the inflows (vehicle demand) and outflows (vehicle retirement) data from MFA studies. The total alloy demand is scaled based on the estimated inflows of all types of vehicles for a given year. Similarly, the total amount of alloy scraps that are potentially available for recycling is scaled based on the outflow of retired vehicles for a given year.

### EoL_MOD

### LCA_MOD
