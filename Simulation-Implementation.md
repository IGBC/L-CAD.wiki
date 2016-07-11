L-CAD implements its simulations as a set of relational tables which together describe a graph. 

Each individual logic structure is represented as a "Generic Logic Interface". These interfaces describe the processing behaviour of a node in the graph, as well as the constraints of the node's connections. The interface is then stored in an index by its unique identifier; simply an ID number it is assigned when created.

Connections are defined as two fields, a source endpoint and a drain (or sink) endpoint. The Connections define the edges (vertices) of the graph. The fields are distinct from each other, therefore the same address range can be used for both source and drain endpoints. This means that the unique identifier of the Generic Logic Interfaces is sufficient to serve as the universal address for all components of the simulation. 

Connections are indexed in triplicate inside the simulation to enable fast lookup times. Connections are indexed by ID, source endpoint, and drain endpoint.