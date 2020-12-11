### Identify the knowledge gaps and technical barriers
Research synthesis is conducted to understand the knowledge gaps and technical barriers. The following issues are identified and are addressed in data set and model development of this project:  
* Key factors of knowledge gaps:
1. The scope (e.g., functional unit, system boundary) varies among individual studies, hence the results are hardly comparable, much less drawing a meaningful conclusion regarding the climate benefits of recycling. 
2. The resolutions of data reported in literature also vary significantly from one study to another. For instance, in some studies, energy consumption is reported at the level of “steel” in general while in others, “steel” is further broken down into subcategories, such as hot/cold rolled steel and galvanized steel. Almost no existing LCA study investigated the scrap recycling at alloy level.
3. As a major source of GHG emissions, energy consumption data of metal manufacturing steps often vary considerably, even for the same technology.
4. Underlying assumptions of modeling approaches are often not transparent. For example, the electric grid mix and corresponding emission factors are seldom disclosed, which creates difficulty for understanding how much of the variation in results between different studies is originated from different assumptions. 
5. Certain important technical details are missing in existing LCA models, including random sorting errors, possible cross-mixing of dismantled vehicle components, etc.
* Technical barriers:
1. A data set of the boundary conditions (e.g., min & max values, coarsest & finest resolutions of a variable) of the factors identified above is not available.
2. A model capable of parameterizing these factors and investigating different configurations of them is not available. 

### System boundary
The system boundary of this study starts with ore extraction and processing for virgin metals and alloy elements and ends with EoL management of retired vehicles, with the exclusion of vehicle distribution and use phases.

<img src="https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/System%20boundary%20of%20this%20study.jpg" alt="Figure 1" width="1000" height="500">

**Figure 1.** System boundary of this study

### Model structure
The major modules and structure of the model are shown in Figure 2. The interactions between modules are described below:
* The "_Data Parsing Module_" provides formatted data regarding vehicle flows, materials and technologies, energy types and emission factors to the Time-Series Module, the Vehicle Manufacturing Module and the LCA Module, respectively.
* The "_Time-Series Module_" transforms the vehicle flow data into annual demand for new vehicles and the number of retired vehicles of each archetype. 
* Tne "_Vehicle Manufacturing Module_" calculates the quantity of alloys (regardless of source) that is needed to meet the alloy demand for vehicle production each year, based on the data from Time-Series Module. Through the modeling of closed-loop recycling within this module, the possible utilization rates of scrap alloys are determined and the amount of virgin materials (i.e., alloys and individual alloying elements) required to collectively meet the total alloy demand is quantified. Specifically, the dynamic mass-balancing algorithm  determines the amount of scrap ingot that could be used for new alloy production and the corresponding virgin materials needed, by minimizing the difference between the AE composition of resulting alloy and the AE specification of virgin benchmark. Through an iterative approach, the dynamic mass-balancing algorithm adjusts the amount of scrap ingot and the corresponding quantity of virginal materials to converge at the designated termination criteria, minimizing the difference between the AE composition of the resulting alloy and the AE specification of virgin benchmark.
* The "_LCA Module_" first calculates the total material output for meeting the alloy demand through a physical input-output table (PIOT) that represents different degrees of fabrication (DoF) of materials (e.g., primary aluminum, aluminum ingot, “Al 1070A cold rolled wrought”, separated aluminum scraps). Next, the energy consumption for manufacturing (or EoL treatment of) the material of a particular DoF is multiplied by source-specific (e.g., coal, electricity) emission factors to estimate the GHG emissions. Finally, the GHG emissions from material manufacturing (including processes associated with EoL treatment) are combined with those from vehicle assembling process to complete the emission inventory for the life cycle.  

<img src="https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/model%20structure.jpg" alt="Figure 2" width="600" height="300">

**Figure 2.** Model structure

### Major activities for model development
The development of modules and helper functions are aimed to accomplish the following taskes.

**Accommodate data with a high resolution:**
Data with a higher resolution could potentialy offer additional opportunities to gain deeper insights of a problem than that with a lower resolution. For example, with data of alloy composition of vehicle components, it is possible to explicitly investigate how different assumptions regarding sorting and re-melting of shredded scraps may affect the AE concentration of the resulting scrap alloys, the corresponding demand of virgin materials for blending, and the amount of final alloys (blended from scrap) that are available for substituting the alloys from virgin sources. On the contrary, if composition data is only aggregated at metal level (e.g., steel, aluminum), which is predominantly employed by existing LCA models, such an in-depth analysis is not feasible and the substitution is likely have to be determined by an empirical rate factor. Hence, particular attentions are paid to create model variations that are commensurate with the resolution of data that is available.

**Create functionalities that represent real-world practices:**
There are multiple situations where functionalities that are crucial for understanding influence of real-world practices are missing from existing LCA models. For instance, by creating step-wise functions and different execution configurations for EoL module, we are able to investigate the possible difference in virgin material needs between "cross-mixing" and "no cross-mixing" scenarios (Figure 3). "Cross-mixing" refers to the situation where same vehicle component (e.g., engine blocks) from different types of vehicles are mixed together before shredding. This could potentially increase the heterogeneity of AE concentration of the re-melted scrap alloy, leading to a higher demand of virgin metals and alloying elements in the subsequent Blending step. Such a situation is likely to occur in real life, however, existing LCA models are not able to account for its potential influence on modeling results.

<img src="https://github.com/zerateltu/VehiReLCA/blob/master/Figures%20folder/Two%20execution%20configurations%20of%20EoL%20module.jpg" alt="Figure 3" width="800" height="400">

**Figure 3.** Execution configurations of EoL module for "cross-mixing" and "no cross-mixing" scenarios

