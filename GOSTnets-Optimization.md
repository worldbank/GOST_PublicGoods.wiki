## Purpose
GOSTnets Optimization is an open source software package used for location analysis, specifically to determine the best locations to place facilities on a network. GOSTnets Optimization also includes scripts for visualizing allocations of demand. This type of analysis is can be applied to many different types of scenarios, including finding the best placements for:

- health facilities
- educational facilities
- police and fire stations

We aim to continue building GOSTnets Optimization, and for it to be able to account for additional types of scenarios, including:

- finding the best ways to expand a power grid network
- finding the best placement of facilities while taking into account service types provided
- including employment centers as additional demand factors in addition to just population

## Background and Literature
In general, geographic optimization of services fall under two types of problems – continuous or discrete. Under the continuous problem, facilities can be located anywhere in the geographic space, while under the discrete problem, they are located at within a set of candidate locations. GOSTnets Optimization only solves discrete problems. 
The modeling and analysis of an operations research (OR) problem in general, evolves through several stages (Bazarra, Jarvis, & Sherali, 2011). The first phase involves a detailed study of the system, data collection, and the identification of the specific problem that needs to be analyzed. The next step involves representing the problem though a mathematical model. It is important to make sure that the model satisfactorily represents the system being analyzed, while keeping the model mathematically tractable. The next step is to come up with a solution. The proper technique must be selected. After a solution is determined, it can be analyzed, and the problem can possibly be restructured. To apply it to the real world, the solution would be implemented. The solution of problems in this manner is intended as a means of generating alternative solutions to inform the decision-making process and not to replace the decision-maker. 

### Network Location Problem Characteristics
Network location problems and models may be classified in a number of ways. Below we highlighting several characteristics of location analysis we are accounting for with GOSTnets Optimization:
#### Number of Facilities to Locate: 
In some problems such as the P-median, P-center, and maximum covering problems; the number of facilities to locate are specified. In other cases, such as the set covering problem, the number of facilities is not specified and is part of the model output.
#### Static Versus Dynamic Location Problems: 
Static models contain inputs that do not depend on time. In dynamic problems, the models must explicitly include multiple periods of time. Different periods might allow us to capture differences in the amount of demand for different time periods. In dynamic problems, we are concerned not only with the question of where to locate facilities but also with the question of when to invest in new facilities or close existing facilities (Daskin, 2011, p.15)
#### Single Versus Multiple-Product Models: 
Single Product models deal with a single homogenous product or service and that all demands are identical. There are cases where a Multiple-Product models can be used to distinguish between different products or services. Multiple products can exiss for the same set of facilities or there can be other cases where products are distinguished by having different demands and facility types.
#### Capacitated vs. Uncapacitated Facilities: 
Many facility location models treat facilities as having unlimited capacity. Capacitated facility models impose explicit capacity limits on facilities. In still other cases, the size of a facility is a model output (Daskin, Network and discrete location problems: Models, algorithms and applications, 2011). 

## Methodology
The network location problems of interest are discrete location problems and can be formulated as linear programming problems in which some of the variables are constrained to take on only integer values. These problems are called integer linear programming problems. An understanding of linear programming is essential to the formulation and solution of many facility location programming problem (Daskin, Network and discrete location problems: Models, algorithms and applications, 2011). The sort of integer linear programming problems that are encountered in network location problems take significantly more computer time in most cases compared to their linear programming counterparts (Daskin, Network and discrete location problems: Models, algorithms and applications, 2011).

## Types of Analysis
The analysis proposes to use three distinct methodologies from the Location-Allocation literature to optimize the location of health facilities. These are: i) p-median problems; ii) partial set covering problems; and iii) maximal set covering problems. Below we describe each methodology.

### P-Median Problem
The P-median problem finds the location of (a pre-specified number of) P facilities to minimize the average travel distance (or time) among all demand points and facilities. The P-median problem can take into account the level of demand at each point (e.g. number of people, or the number of visits).

[P-Median Problem formulation](https://user-images.githubusercontent.com/2665840/63295158-fce28800-c299-11e9-9048-3a7a11a282ba.PNG)
*source: Daskin, M. (2011). Network and discrete location problems: Models, algorithms and applications. New York: John Wiley and Sons*

### Partial Set-Covering Problem
The partial set covering problem can be used to determine the minimum number of facilities and their locations in order to cover a given fraction of the population within a pre-specified maximum distance (or time) coverage.

[Partial Set-Covering Problem Formulation](https://user-images.githubusercontent.com/2665840/63295227-1f74a100-c29a-11e9-8f96-0fa07f2ae759.PNG)
*source: Daskin, M. S., & Owen, S. H. (1999). Two New Location Covering Problems: The Partial P‐Center Problem and the Partial Set Covering Problem. Geographical Analysis, 31(3), 217-235.*

### The Maximal Covering Location Problem (MCLP)
The Maximal Covering Location Problem determines the location of P facilities in order to maximize the demand covered within a pre-specified maximum distance coverage.

[The Maximal Covering Location Problem (MCLP) formulation](https://user-images.githubusercontent.com/2665840/63295233-23082800-c29a-11e9-8aeb-cd2a1060a157.PNG)
*source: Church, R., & Velle, C. (1974). The Maximal Covering Location Problem. Papers in Regional Science, 32(1), 101-18.*

## Process
Like most other OR problems. GOSTnets Optimization involves a data preparation phase. Necessary input data must be obtained, cleaned, and transformed. Then a type of analysis is chosen, each type of analysis has a well-defined model description. The modeler formulates problem and puts it into a form that can be passed along to a solver. Several different compatible solvers exist that are compatible with the modelers, including CPLEX, COIN, and gurobi. After the optimal results are obtained, there are post-processing and visualization steps to do.

### Data Preparation
Data can be obtained by downloading data from OpenStreetMap or by importing existing data in shapefile format. Using the GOSTNets libraries the data is ultimately transformed into a graph format. An Origin Destination (OD) matrix is also create d and is used as an input to the Models.

### Modeler
These are written in Python and Julia and are the different options to choose for 'Step 6'. Essentially what is occurring here is that the modeling script is reading in the input parameters and compiling the essential components required to build the chosen OR mathematical model. These components include decision variables, objective function, constraints, and the data.

Note: For the Python based models we are using the PuLP optimization library. We had trouble being able to run these models for large problem sizes, from what we think is the custom PuLP objects being able to handle the large OD matrices. We have more success with Julia, so we are starting to shift to using Julia for the modeling.

### Solvers
The models in both Python and Julia can connect to external solvers including Cbc COIN, CPLEX,and gurobi. Cbc COIN is an open source solver and is very easy to use, and is adequate to solve problems of a small size. CPLEX and gurobi are commercial solvers that are much more preformant. You must make sure you have the license install on your computer and have the necessary packages installed. These solvers are recommended for larger problem sizes.

#### Post-Processing and Visualization
The analyst must understand the results and verify that they make sense and determine if the problem successfully solved to optimality. Visualization is both a way to aid in the interpretation of the results as well as communicate the results to external stakeholders.
