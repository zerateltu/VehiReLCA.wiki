### List of modules and [current status]
1. Data_parsing_MOD: data parsing module (that calls "Metal_data_parsing" function) [Done, wait for final check]
2. MFA_MOD: generates number of vehicles (demand and retirement) of each type for a given span of years [Done, wait for final check]
3. EoL_MOD: generate scrap reusability by explicitly considering AE concentration [Done, wait for final check]
4. LCA_MOD: calculates the energy and GHG emissions of the vehicle life cycle (excluding use phase) [Done, wait for final check]
5. Visualization_MOD: generates plots of the LCA results [Done, wait for final check]
6. Wrapper_MOD: a wrapper that runs all modules by a given execution configuration [Not started]


### List of helper functions and [current status]
* 1(a) Metal_data_parsing: a general function for parsing input data [Done, wait for final check]
* 3(a) Dismantling: a function to calculate the mass distribution of dismantling components from hulk
* 3(b) Shredding: a function to calculate the mass distribution of shredding components and hulk
* 3(c) Sorting_and_remelting: a function to 1) determine the mass distribution of shredded scraps between different metal groups; 2) forming intermediate scrap alloy by metal groups
* 3(d) Blending: a function to calculate the primary material need for blending the intermediate scrap to "on-spec"
* 3(f) Car_hulk_sum: a function to sum up the total mass of car hulk (and what's left from dismantling), for shredding