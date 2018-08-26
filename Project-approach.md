### Current 
Research synthesis is applied to understand the 
It should be noted that these recycling benefits are contingent upon other settings (e.g., vehicle material composition, material manufacturing energy consumptions) employed in GREET2 model, the selection of which may vary if the underlying assumptions and/or data sources change. Given the rapid technology advance and market shifts, such changes are expected and should be systematically parameterized and incorporated into the research to reflect the current knowledge. A review of recent studies (Table 2), however, indicates that a consistent framework is missing and several methodological issues are identified. Firstly, the scope (e.g., functional unit, system boundary) varies among individual studies, hence the results are hardly comparable, much less drawing a meaningful conclusion regarding the climate benefits of recycling. Next, the resolutions of data reported also vary significantly from one study to another. For instance, in some studies, energy consumption is reported at the level of “steel” in general while in others, “steel” is further broken down into subcategories, such as hot/cold rolled steel and galvanized steel. Thirdly underlying assumptions are often not transparent. For example, the electric grid mix and corresponding emission factors are seldom disclosed, which creates difficulty for understanding how much of the variation in results between different studies is originated from different assumptions. Finally, as it is hardly possible to automate the procedure of updating settings, manually executing the GREET2 model to systematically analyze the varying factors (e.g., to exhaust all possible combinations of low and high values of process energy consumptions) is not feasible. In addition, despite that GREET2 model defines a large collection of steps involved in vehicle manufacturing processes, such a highly-detailed data management and modeling approach is not adequately adopted by other researchers. As a result, there is a significant challenge in mapping the literature data to the appropriate entries of the GREET2 model. Thus, a model capable of parameterizing these underlying assumptions and accommodate data with different resolutions for a consistent evaluation of climate benefits is currently not available. These issues create a challenge for policy design and planning future research efforts that aim to promote the recycling of scrap metals in passenger vehicles.

### System boundary
The system boundary of this study starts with ore extraction and processing for virgin materials and ends with EoL management of retired vehicles, with the exclusion of vehicle distribution and use phases.

<img src="https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/System%20boundary%20of%20this%20study.jpg" alt="Figure 1" width="1000" height="500">

**Figure 1.** System boundary of this study

### Model structure
The major modules and structure of the model are shown in Figure 2. The interaction between modules are described below:
* The "Data_parsing_MOD" reformats the input data into the required formats by subsequent modules. 
* The "MFA_MOD" provides new vehicle demand and number of vehicles retired in a given year, which is fed to both "EoL_MOD" and "LCA_MOD". 
* In "EoL_MOD", the amount of treated scrap alloys (i.e., meeting the specifications) available for offsetting the demand of alloys for new vehicle production are calculated based on the number number of vehicles retired and corresponding alloy composition of vehicle components for a given year. The corresponding demand for virgin metals and alloying elements (for blending) are calculated too.
* In "LCA_MOD", the total demand of alloys for new vehicle production are calculated based on the number of new vehicles to be produced and corresponding alloy composition of vehicle components for a given year. The total demand is updated by subtracting the amount of treated scrap alloys. The final amount of virgin materials (i.e., alloys, bulk metals and alloying elements) are calculated as: **"Total virgin alloy demand - alloy from scrap reuse + bulk metal for dilution + AE for addition"**. The total energy consumption and GHG emissions are calculated by multiplying the material demand with corresponding embedded and process energy values for manufacturing. 

<img src="https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/Model%20structure.jpg" alt="Figure 2" width="500" height="400">

**Figure 2.** Model structure

### Major activities for model development
**Create new functionalities:**
There are multiple cases where new functionalities are needed to enable a . For instance, by creating step-wise functions and different execution configurations for EoL module, we are able to investigate the possible difference in virgin material needs between "cross-mixing" and "no cross-mixing" scenarios (Figure 3). "Cross-mixing" refers to the situation where same vehicle component (e.g., engine blocks) from different types of vehicles are mixed together before shredding. This could potentially increase the , leading to higher virgin metal demand in the subsequent Blending step. Such a 

<img src="https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/Two%20execution%20configurations%20of%20EoL%20module.jpg" alt="Figure 3" width="800" height="400">

**Figure 3.** Execution configurations of EoL module for "cross-mixing" and "no cross-mixing" scenarios

**Automate uncertainty analysis:**

**