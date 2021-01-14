

This class represent a directional weighted graph.
The object DiGraph responsible for creating, modifying and maintaining a directional weighted.
It uses Node object to create vertices.
The implementation  based on an dictionary representation.
[more info](https://github.com/KoralElbaz/OOP-Ex2)

#### example for simple graph:
![](https://github.com/sivanyahav/OOP-Ex3/blob/main/data/SimpleGraph.png)
# Class objects

 1. `dict() nodes`- represents all the nodes in the graph and their keys.
 2. `dict() neighbors`- represents all nodes in the graph and all nodes that each are connected to.
 3. `dict() connect_to_me`- represents all nodes in the graph and all nodes connected to each node
 4. `mc`- represents the number of changes made on the graph.
 5. `count_edges`- represents the number of edges in the graph.



# Class method's


|method | Description|
|--|--|
| v_size | Returns the number of vertices in the graph. |
| e_size | Returns the number of edges in the graph. |
| get_all_v | Returns a pointer for a  collection representing all the nodes in the graph. |
| all_in_edges_of_node | Returns a dictionary of all the nodes connected to (into) node_id. |
| all_out_edges_of_node | Return a dictionary of all the nodes connected from node_id |
| add_edge| Adds an edge with a weight between two desired nodes. If the edge already exist or one of the nodes dosn't exists the functions will do nothing |
| add_node | Adds a node to the graph by given a node_id.If the node already exist the functions will do nothing. |
| remove_edge |  Deletes the edge from the graph.If the edge doesnt exist the function will do nothing. |
| remove_node | Deletes the node (with the given ID) from the graph  and removes all edges which starts or ends at this node.If the node id doesn't exists the function will do nothing. |
| get_mc | Returns the number of changes made to the graph. |
| __repr__ | Print the graph. |
| __eq__ | Checks whether two graphs are equal. |
