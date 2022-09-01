The ant farm traversal problem boils down to the following sub-problems:
* Maximum flow problem, up to **N** number of ants
* Multiple shortest paths problem with deconfliction
    * Optimal shortest paths set for **N** number of ants
* Step minimisation for **N** ants to traverse across **P** paths set.

>For **N** number of ants, and a given network, find the optimal set of paths through the network that results in the fewest steps for all ants to traverse. Then allocate ants to paths to achieve the minimum steps.

In the following sections, we will gradually build on our solution with the following topics:
* Maximum flow problem
* Towards an algorithm
* Edmonds-Karp algorithm
* Modifications to Edmond-Karp
* Data structure

## Maximum flow problem
[Maximium flow problem](https://en.wikipedia.org/wiki/Maximum_flow_problem): _finding the set of paths through a "transportation" network that maximises flow-through_. 

Our ant farm is a network connecting a **##start** room and an **##end** room. The network is composed of interconnected **rooms** and **links** (a.k.a, edge. connecting any two rooms). Each **room** of the network has a capacity of **one** ant. Assuming a steady state condition, find the maximum flow from **##start** to **##end** up to **N** number of ants.

However, the max-flow problem is not sufficient for solving the optimal ant-farm traversal problem. The max-flow problem yields a network with augmented **flows**, and a maximum **value of flow**. This does not guarantee paths with minimum steps for **N** ants to traverse the network. The following are not addressed by the Max flow problem:
* Shortest multiple paths problem
* Optimal paths set for **N** ants
* Step minimisation through path set

>We will focus on how we find the minimum steps in the [Modifications](#modifications-to-edmonds-karp) section. For now, the Maximum flow problem is useful for understanding the basis of our algorithm.

### Problem description
To satisfy the Max flow problem, assign **flow** to edges so as to:
* Equalize inflow and outflow at every room.
* Maximise flow sent from **##start** to **##end**

>The below problem description is a special case specific to Lem-in, where **capacity** is strictly equal to **1**

A **flow** (f) is an assignment of weights to edges so that:
* Capacity: 0 &#x2264; f(e) &#x2264; 1
* Flow conservation: flow leaving **room** = flow entering **room** (except for **##start** and **##end**).

1. A Network with 0 flow value:
![Network with 0 flow](https://github.com/Caruychen/image_media/blob/main/lem-in/Lem-in%20diagrams.jpg)

2. A Network with partial flow: (flow = 1)
![Network with 1 flow](https://github.com/Caruychen/image_media/blob/main/lem-in/Lem-in%20diagrams-2.jpg)

3. A Network with maximum net flow to **##end**: (flow = 3)
![Network with 3 flow](https://github.com/Caruychen/image_media/blob/main/lem-in/Lem-in%20diagrams-3.jpg)

## Towards an algorithm
### Greedy Algorithm
---
* Start with flow = 0 for each **edge**
* While (there exists an augmenting path)
  * Find a path **P** from **##start** to **##end** where each edge has 0 flow (f(e) == 0)
  * Accumulate flow value in network
  * **Augment** flow along path **P**
---

The greedy algorithm will be able to achieve the resulting max flow in the diagram above, and returns a flow value.

### Why the greedy algorithm fails?

Once the greedy algorithm increases flow on an edge, it never descreases it. Consider the network below:
* The unique max flow should have two paths:
    * Start -> B -> A -> D -> End
	* Start -> C -> F -> E -> End
* The greedy algorithm may choose:
    * Start -> B -> E -> End
	* The greedy algorithm will get stuck after the first path
![subject3 network with 1 flow](https://github.com/Caruychen/image_media/blob/main/lem-in/Lem-in%20diagrams-4.jpg)

>Bottom line: Algorithm needs to be able to "backtrack"

### Reverse mechanism

We need a mechanism to "reverse" the edge, by creating an implicit **residual capacity**

![residual flow diagram](https://github.com/Caruychen/image_media/blob/main/lem-in/Lem-in%20diagrams-5.jpg)

We assume a "reverse edge" wherein the residual capacity for this edge is the inverse of the original edge.
* When flow == 0
    * residual capacity in both directions equal 1
* When flow == 1
    * there is only residual capacity in the direction opposite to flow

### Ford-Fulkerson method

The [**Ford-Fulkerson**](https://en.wikipedia.org/wiki/Ford–Fulkerson_algorithm) augmenting path algorithm incorporates this kind of reverse mechanism:

---
* Start with flow = 0 for each **edge**
* While (there exists an augmenting path)
    * Find a path **P** in the **residual network**
    * Accumulate flow value in network
    * **Augment** flow along path **P**
---

A key property of the **Augment** function is that it will reverse the **flow** f(e), should the edge already contain a flow.
* If f(e) == 0
    * Set f(e) = 1
    * Set edge_to direction to augmented "to" direction
* If f(e) == 1
    * Set f(e) = 0

## Edmonds-Karp algorithm
The [Edmonds-Karp algorithm](https://en.wikipedia.org/wiki/Edmonds–Karp_algorithm) is identical to the Ford-Fulkerson algorithm, except that it defines the search order when finding the augmenting path. We implement a [Breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search) which finds the shortest path that has available residual capacity.

A unique property of the Edmonds-Karp algorithhm, is that the length of the shortest augmenting path increases monotonically. We can take advantage of how it uses BFS to extract the set of shortest paths.

### Arriving at the final algorithm
The last thing that needs to be done, is to extract the paths from the network during each augmentation, and choose the optimal flow-state for **N** ants.

The current Edmonds-Karp still returns just the maximum flow value of the network. We are in search of:
* Optimal multiple shortest paths for **N** ants through a network.

The best result may be fewer paths than the maximum flow value, but it takes the least steps for the given ants to traverse. So our algorithm needs to do the following:
* Derive the optimal **path set** that takes the fewest steps for **N** ants to traverse.
* Find the **flow state** of the network that yields the above **path set**
* Allocate ants across the optimal path set that achieves the minimum steps.

## Modifications to Edmonds-Karp

Here is the final modified version of the Edmonds-Karp algorithm

---
* Start with flow = 0 for each **edge**
* While (there exists an augmenting path)
    * Find a path **P** in the **residual network**
    * **Augment** flow along path **P**
	* Derive a **pathset** from flow Network
    * Keep the best **pathset** seen so far
* Assign ants to path set
---
The Breadth First Search is called twice in each iteration of this function. They occur at the following stages: 
1. Find a path **P** i the **residual network**
   1. BFS is called to seek the next shortest augmentable path that has residual capacity to the end node.
2. Derive a **pathset** from flow network
   1. After augmentation, the second BFS traverses the flow network to capture a "snapshot" of paths with flow. This returns all paths leading to the end node. A property of the augmentation is that it leaves no overlapping paths, which means each separate path is a unique set of nodes.

At this stage, the algorithm solves the mutliple shortest paths problem with deconfliction. The resulting pathset will be optimal for the given **N** number of ants.

## Data Structure
The ant farm network is implemented with an [Adjacency list](https://en.wikipedia.org/wiki/Adjacency_list).

We chose an adjacency list due to the greater space efficiencies it offerse for more sparce graphs. The space usage of an adjacency list is proportional to the number of edges and vertices in a graph. This is an improvement over an adjacency matrix, which uses space proportional to the square of the number of vertices.

Adjacency lists are also more efficient in the operations performed. The neighbours of each node can be listed in time proprtional to the degree ofthe node. For adjacency matrices however, this takes time proportional tothe number of vertices in the graph, which may be significantly higher than the degree.  The main trade off of using adjacency lists however, is that it is slower to test whether two vertices are adjacent to each other.

The data struture is implemented with 3 main elements:
* Flow edge
* Flow node
* Flow network

The **Flow network** is the mother data structure, which ties the adjacency list together. We also take some inspiration from Object-Oriented programming, where each of these elements are a distinct struct with their own set of distinct API functions.

---

### Flow edge
The **flow edge** represents the link/tunnel between nodes (i.e. rooms). Since the edge capacity is effectively just 1 ant, we are able to combine flow and capacity representation in a single field **flow**. Flow is effectively a binary state.

![t_flow_edge](https://github.com/Caruychen/image_media/blob/main/lem-in/t_flow_edge.jpg)

#### Field description
The fields **from** and **to** describe the **index** of the respective nodes at both ends. The nodes are part of an indexed array, where each node is an element of the vector in flow_network.

The **flow** field is treated as a binary state. It is crucial to how path augmentation is implemented, as well as in deciding whether there is residual capacity in either direction.
* When FLOW == 0
  * Bi-Directional
  * There is residual capacity in both directions
  * The directionality of **from** and **to** are agnositc
* When FLOW == 1
  * Directional
  * There is only residual capacity towards **from**
  * Directionality is embedded into **from** and **to**

#### API
Below are the API functions exposed for t_flow_edge:
* `t_flow_edge	*edge_make(const long from, const long to);`
* `long					edge_other(t_flow_edge *edge, const size_t node);`
* `int			edge_has_residual_capacity_to(t_flow_edge *edge, const size_t to, t_vec *adj_list);`
* `int			edge_has_flow_to(t_flow_edge *edge, const size_t to, t_vec *adj_list);`
* `int			edge_augment_flow_to(t_flow_edge *edge, const size_t to, t_flow_network *network);`

---

### Flow node
Flow node represents a single room of the ant farm network. Each node is an indexed element of the flow_network adjacency list.

![t_flow_node](https://github.com/Caruychen/image_media/blob/main/lem-in/t_flow_node.jpg)

#### Field description
* **Alias**: holds a string that is the name of the room
* **edges**: a "bag" or vector of edges, which describe the links between adjacent rooms.
* **dst_to_start**: distance to start, in which the BFS function accumulates and stores the computed distance to the start node.
* **dst_to_end**: distance to end, in which the path extraction leaves a memo of how far each node is from the end node.
* **is_free**: indicates whether the node is part of a chosen path or not.
  * 0: not free
  * 1: free
* **is_via_augment**: used internally during the BFS iteration. Stores whether the node was accessed via another free node, or a non-free node.
  * 0: accessed via free node
  * 1: accessed via non-free node
* **path_id**: If the node is part of a flow path, the ID of the specific path is stored for the node. The ID corresponds to the index of the last node before the end node.

There are a number of optimisations for Lem-in which required some elemends of dynamic programming. The fields **dst_to_start**, **dst_to_end** and **path_id** is primarily used for these optimisations.

**is_free** and **is_via_augment** is used as part of the edge reversal decision making during the BFS function call.

#### API
Below are API functions exposed for t_flow_node:
* `int			node_make(t_flow_node *node, char *alias, int x, int y);`
* `int			node_push(t_flow_node *node, t_flow_edge *edge);`
* `t_flow_edge	*node_get(t_flow_node *node, size_t index);`
* `void		node_free(t_flow_node *node);`

---

### Flow network
The flow network is an adjacency list, which represents the whole ant nest graph. 

![t_flow_network](https://github.com/Caruychen/image_media/blob/main/lem-in/t_flow_network.jpg)

#### Field description
* **adj_list**: The vector holding each of the rooms in the network.
* **source**: Index of the start room
* **sink**: Index of the end room
* **n_ants**: Total number of ants
* **edge_list**: an auxilliary array of pointers to all edges. This is primarily used for easier memory management by the program.

#### API
Network graph API:
* `int			network_init(t_flow_network *network);`
* `int			network_add_node(t_flow_network *network, char *alias, int x, int y);`
* `int			network_add_edge(t_flow_network *network, t_flow_edge *edge);`
* `t_flow_node	*network_get(t_flow_network *network, size_t index)`
* `void		network_free(t_flow_network *network)`

Network searching and augmentation functions:
* `int			network_has_augmenting_path(t_flow_network *network, t_bfs_utils *bfs_utils);`
* `int			network_augment(t_flow_network *network, t_trace trace);`
* `t_pathset	network_export_pathset(t_flow_network *network, t_bfs_utils *bfs_utils);`
