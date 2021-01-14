

#### This class represents a Directed (positive) Weighted Graph Theory Algorithms including
# Class object's

`graph`- the which this set of algorithms operates on.

# Class method's



|method | Description|
|--|--|
| getGraph | returns the directed graph which the algorithm works on. |
| load_from_json | Loads a graph from a json file. |
| save_to_json| Saves the graph in JSON format to a file. |
| shortest_path(id1,id2) | Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm. |
| connected_component(id1) | Finds the Strongly Connected Component(SCC) that node id1 is a part of. |
| connected_components| Finds all the Strongly Connected Component(SCC) in the graph using trajan algorithm. |
| plot_graph| Plots the graph. |
| __eq__ | Checks whether two algo graphs are equal. |


# Algorithm's

 1. `trajan`- The Function goes over all unvisited vertices in the graph and operate the DFS function on them.
 
 ![](https://github.com/sivanyahav/OOP-Ex3/blob/main/data/trajan.gif)
 
 2. `dfs` - The basic idea of the algorithm is as follows: Select a start node and push all the nodes adjacent to it in line. Select a queue node to select the next node to visit and push all its nodes adjacent to the queue. Repeat this process until the queue is empty. However, make sure that the nodes where visitors visit are marked. This will prevent you from visiting the same junction more than once.
 
![](https://github.com/sivanyahav/OOP-Ex3/blob/main/data/dfs.gif)
 
 3. `Dijkstra's`- For each vertex that is a neighbor of src, we will indicate whether they visited it or not and how far it is from src. At first all the vertices are marked as not visited, and their distance is defined as infinity.
As long as there are peaks we have not visited:
Mark v (current vertex. In the first iteration this is the vertex of the source) as the vertex visited.
For any ni vertex that is a neighbor of v and we have not yet visited it:
ni is updated so that its distance will be equal to the minimum value between two values: between its current distance, between the weight of the arc connecting ni and v and more the distance between src and v.
Select a new vertex as the vertex at this distance from the source node src is the shortest of all the vertices in the graph we have not yet visited.
The algorithm ends when the new vertex is the destination or (to find all the fastest trajectories) when we have visited all the vertices.
 
![](https://github.com/sivanyahav/OOP-Ex3/blob/main/data/%D7%93%D7%99%D7%90%D7%A1%D7%98%D7%A8%D7%94.gif)
