# Habitat Suitability Modeling for Valley Elderberry Longhorn Beetle (VELB)
## Comparing ArcGIS modeling, Logistic Regression and Random Forest modeling approaches to best determine suitable area for VELB within California State Conservancy (CSC) areas

### Repository Structure 
type 

### Project Overview
The Valley Elderberry Longhorn Beetle (Desmocerus californicus dimorphus) and its host plant, elderberry shrubs (Sambucus spp.), resides in riparian habitats within Northern California. The VELB has been listed as endangered by the U.S. Fish & Wildlife Service (USFWS) under the Endangered Species Act (ESA) due to decline in individuals and critical riparian habitat. These beetles' have been listed as endangered primary due to human interferences, such as habitat fragmentation from agricultural and urban land use, pesticide use on host elderberry shrubs, and the introduction of non-native invasive plant and animal species competing for resources or predating on VELBs. 

Environmental modeling approaches are tools utilized for habitat conservation planning, but different methods may produce different spatial outcomes. For species with not much avaliable monitoring or sighting data, especially for endangered species, different environmental models might produce varying results. Differences in model results can lead to inaccurate area measurements, potentially leading to further issues when conserving an endangered species. Comparing the results of different modeling approaches to the same environmental issue clarifies the differences and limitations between each methods, and ensure accuracate measurements that can be reproduced across all methods.

This project began as an independent Intro to ArcGIS Pro cource final project, using rule-based approaches to determine areas suitable for habitat management practices for the endangered VELB within current California State Conservancy (CSC) areas. It was extended into a reproducible geospatial modeling workflow as a Python script using the ModelBuilder tool. The project extended into comparing three different modeling approaches; GIS-based, Logistic Regression and Random Forest modeling approaches to determine suitable habitat for the endangered valley elderberry longhorn beetle. The calculated area (in kilometers squared) of potential habitat conservation areas within the CSC areas that has been visualized within the ArcGIS habitat modeling map will be compared against the remaining two modeling methods. The project will evaluate the effectiveness of these different modeling approaches in accurately determining useful riparian habitat areas within CSC areas that could be focued towards VELB conservation practices.

### Approaches

a. Rule-based GIS workflow
b. Logistic Regression 
c. Random Forest classification

### Research Question 
Is there a difference between rule-based GIS analysis, logistic regression and random forest modeling approaches in identifying areas of suitable riparian habitat within current California State Consevancy (CSC) areas that intersects with necessary riparian habitats for the protection and recovery of the endangered Valley Enderberry Longhorn Beetle and its host plant?

### Projected Outcomes

Determine suitable area for habitat conservation based on historical range, human interference, and the intersection between the estimated occurance and habitat range, currently conserved land in California, and riparian habitats. 

### Methods
a. Rule-based GIS Suitability Mapping
  -Determine suitable area for habitat conservation based on historical range, human interference, and the intersection between the estimated occurance and habitat range, currently conserved land in California, and riparian habitats. 
  -Uses a series of spatial tools:
    1. Georeference and digitalize VELB sighting range from .jpg map image
    2. Intersect known California State Conservancies (CSC) areas with VELB habitat range layer; create proposed area within CSC areas that is suitable for VELB-specific habitat management
    3. Buffer highways and remove from selected habitat area
    4. Erase currently protected areas of state from proposed habitat management range
b. 
c.
### Outputs

### Abstract/Workflow

### Tools Used

### Limitations


















