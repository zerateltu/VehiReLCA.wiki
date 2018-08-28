### List of modules and [current status]
1. Data_parsing_MOD: a data parsing module [_Done, wait for final check_]
2. MFA_MOD: generates number of vehicles (demand and retirement) of each type for a given span of years [_Done, wait for final check_]
3. EoL_MOD: calculates the amount of scrap alloys that can be used for closed-loop recycling [_Done, wait for final check_]
4. LCA_MOD: calculates the energy consumptions and GHG emissions of the vehicle life cycle (excluding vehicle distribution and use phases) [_Done, wait for final check_]
5. Visualization_MOD: generates plots of the LCA results [_Needs update_]
6. Wrapper_MOD: a wrapper that runs all modules by a given execution configuration [_Not started_]

### List of helper functions and [current status]
* 1(a) Metal_data_parsing: parses input data [_Done, wait for final check_]
* 3(a) Dismantling: calculates the mass of dismantled vehicle components [_Done, wait for final check_]
* 3(b) Shredding: calculates the mass and alloying element concentration of shredded components and car hulk [_Done, wait for final check_]
* 3(c) Sorting_and_remelting: 1) determines the mix of shredded scraps from different metal groups; 2) forms intermediate scrap alloy by metal groups [_Done, wait for final check_]
* 3(d) Blending: calculates the virgin bulk metal and alloying elements needed for blending the intermediate scraps to required specifications [_Done, wait for final check_]

### Data_parsing_MOD
This module calls "Metal_data_parsing" function to parse the input data for the subsequent modules.

### MFA_MOD
This module uses an exogenous variable to input the inflows (new vehicles) and outflows (retired vehicles) data from MFA studies. The total alloy demand is scaled based on the estimated inflows of all types of vehicles for a given year. Similarly, the total amount of alloy scraps that are potentially available for recycling is scaled based on the outflow of retired vehicles for a given year.

### EoL_MOD
**Dismantling:**
After retired vehicles are collected, the “de-polluting” process removes the battery, air conditioning refrigerant, fuel and other fluids. Next, different components of the vehicle (e.g., engine, wheels, tires) are dismantled for reuse/remanufacturing or for shredding (separately). The remaining “hulk” of the vehicle is sent to shredding to retrieved the scrap metal for recycling purpose. For the purpose of this study, we focus solely on dismantled vehicle parts and car hulk that are shredded for scrap metal recycling. 

As illustrated in Figure 1, the mass of different alloys from a single vehicle (of a certain type) that enter the recycling stream can be calculated by:

![Figure 1](https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/Dismantling_cal.jpg)
**Figure 1.** Calculation procedure for scrap alloys in Dismantling step

Where:
	**_Mat_com_matrix_**: an alloy (row=n) by vehicle component (column=j) matrix that contains the normalized mass composition of each vehicle component (kg/component), (n,j);
	_**v_c**_: a vector of vehicle components and their mass (kg component/vehicle), (j,1);
	_**v_s**_: a vector representing the portion of components (%) entering the recycling stream, (j,1)

A Hadamard product is taken between _**v_c**_ and _**v_s**_ to calculate the mass of vehicle components that enter the recycling stream. The resulting vector is then diagonalized and dot-producted by **_Mat_com_matrix_**. The resulting matrix is scaled up by the (k) types of vehicles and corresponding volume (m) to form a 3D tensor “Scrap_Com_Vehi_matrix” where the rows (n) and columns (j) represent the total mass of different alloys (to be shredded) from different components of a certain type of vehicle, respectively; and the third dimension representing each of the k types of vehicles that corresponds to a specific (n,j) matrix.

**Shredding:**
The scrap alloy mix vector (Sam_v, nx1) contains the mass of scrap alloys of different metal groups from shredding a certain type of vehicle component (Figure 2). In addition to mass, it is necessary to know the AE compositions of alloys such that the virgin material demand during Blending step could be quantified.

![Figure 2](https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/Shredding.jpg)
**Figure 2.** Illustration of deriving “scrap alloy mix matrix (Sam-m)”

Where:
	_**Sam_m**_: mass of AE (m) in a scrap alloy (n) from a certain type of component, kg, (n,m);
	**_Sam_v_**: mass of scrap alloy (n) from a certain type of component, kg, (n,1);
	_**Alloy_com_matrix**_: normalized mass of AE (m) in a certain alloy (n) (kg/kg alloy), (n,m)

**Sorting and re-melting:**
The shredded scraps are sorted by their respective metal groups. Due to imperfect sorting, some scraps of other metal groups may also be mixed into the designated scrap stream, which may lead to potential contaminations and hence more virgin material uses during Blending step. We use a random sorting error algorithm to represent different imperfect sorting situations.

For example, separating scrap aluminum alloys from the rest of shredded scraps may be subject to a 2% random soring error (Figure 3). The following multi-step approach is applied to derive the sorted scrap aluminum alloy stream by explicitly considering the random soring error:
1. Sum up the AE mass of shredded scraps of aluminum (summation across rows of aluminum alloys)
2. Accordingly, sum up the AE mass of shredded scraps of other metal groups (summation across rows, by metal group)
3. 2% by mass of scrap aluminum alloy mix (from summation) is set aside (subtraction from the “scrap group-AE matrix” to form “set-aside matrix”); 
4. Accordingly, 2% by mass of scrap alloy mix of other metal groups (from summation) is set aside (subtraction from “scrap group-AE matrix” to form “set-aside matrix”);
5. Random shuffling of the rows of “set-aside matrix”;
6. Add the shuffled “set-aside matrix” back to “scrap group-AE matrix” (element-wise addition)

<img src="https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/Sorting%20w%20rand%20error.jpg" alt="Figure 1" width="400" height="200">

**Figure 3.** Illustration of applying a random sorting error

After sorting, the shredded scrap alloys of same metal group are re-melted, during which the some of the AEs are oxidized and entrained in the slag while others remain in the bulk liquid metal phase. To quantify the distribution of individual AEs requires metallurgical experiments and detailed thermodynamic modeling, which is beyond the scope of this study. A “thermodynamic filter matrix”, based on the yield data of AEs (in resulting intermediate scrap alloys) during re-melting process collected from literature, is applied to the sorted scrap flows (rows of the “scrap group-AE matrix”) to derive the intermediate scrap alloy matrix (where each row represents an intermediate scrap alloy of certain metal group)

**Blending:**
After the intermediate scrap alloy is allocated to make different target alloy, blending may be necessary to ensure that none of the AEs exceed the limit of the respective target alloys. The following steps are involved in the blending process:
1. _Dilution of bulk metal_: bulk metal is added to reduce the concentrations of certain AEs that are initially over the limit of the target alloy.
2. _Addition of alloying elements (AEs)_: after dilution, the concentrations of certain AEs may fall below the limit; therefore, additional mass of these AEs need to be added to maintain the functionality of the target alloy.
3. _Re-balancing_: blending also increases the total mass of the resulting target alloy, which may cause a surplus in its supply to the designated application (e.g., manufacturing a certain number of engines) and hence indicates an “over-allocation” of intermediate scrap alloy to this target alloy. Such an “over-allocation” may lead to an insufficient allocation of intermediate scrap alloy supply to other target alloys, leading to a higher demand for target alloys produced from virgin sources to fulfill the corresponding designated applications. Therefore, a re-balancing step may be necessary to: (1) re-allocate the mass such that minimal extra intermediate scrap alloy is assigned to making a certain target alloy while (2) ensuring that the demand for that target alloy is met after blending. Ideally, after re-balancing, a proper amount of the intermediate scrap alloy is allocated for manufacturing a certain target alloy such that mass of that target alloy after blending is equal to the demand for a designated application. Finally,feed the re-balanced mass allocation of intermediate scrap alloy to the beginning of the Blending step to update the virgin materials demand.

_**Detailed equations employed in the Blending function are summarized in the SI of the manuscript (in preparation) and will be available to public upon the publication of the article**_

### LCA_MOD
The core of the LCA module is a physical input-output table (PIOT, dimension=n,n) that contains the metals of different degrees of fabrication (e.g., steel hot rolled, steel hot rolled & stamped). As the alloy demand vector y (n,1) is likely different between vehicle components (e.g., powertrain, body-in-white), the calculation of environmental impacts is an iterative process where each vehicle component undergoes the same calculation procedure illustrated below (Figure 4) and the total environmental impacts are summed across all components for an entire vehicle.

![Figure 4](https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/LCA_module_component_lvl%20no_title.jpg)
**Figure 4.** Calculation procedure for environment impacts from vehicle component manufacturing

The first step is to calculate the total material output vector x (n,1) using Leontief inverse of the PIOT (PIOT_A) and material demand vector y for a given vehicle component. Meanwhile, the normalized energy consumption for manufacturing individual material (vector EO) is broken down into several energy sources (vector ES) by a Hadamard product between the two vectors. The resulting vector is then multiplied (Hadamard product) by an energy efficiency (per energy source) vector (eff) to arrive at a normalized energy consumption matrix (m,n) with each row and each column representing energy use from a certain source (e.g., electricity use) and a certain manufacturing process (e.g., hot rolling of steel), respectively.

The second step is to multiply the resulting matrix with the total material output vector x such that the total energy consumption (by energy source) is obtained (a mx1 vector). The final step is to multiply this vector with an emission factor (by energy source) vector (EF) to arrive at the total emission for manufacturing a specific vehicle component.