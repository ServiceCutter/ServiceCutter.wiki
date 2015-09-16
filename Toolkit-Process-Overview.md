Input: 

* Data Attributes
* Relationships between data 
** aggregate, composite
** same "whole", entities
** relationships between entities
* Maybe core concepts/objects (verb or noun) of the domain? 
* Business transactions with read&writes (input by use case/user story?)
* Business Rules? 
* Consistency requirements or other quality attributes?

Configuration:
* Number of min/max amount of Bounded Contexts for output?

Modelling/Processing: 
* Coupling (Afferent, Efferent) 
* Handling of Dependencies and shared concepts between bounded Contexts (Foreign keys). How can we handle different views/model on the same concept?
* Graphic metric for centrality  

Output:
* 1..n suggestions for groups of data (and functionality?)
** Each group defines a bounded context? what about aggregations?
* Meta-Data added to suggestions (like Coupling and dependencies between the groups)