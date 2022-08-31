Solving the complete ant-farm traversal problem involves the following sub-problems:
* Network maximum flow problem, up to **N** number of ants.
* Deciding the optimal flow state of the network
  * Given **N** number of ants, what is the optimal set of shortest paths (path-set) through the network that minimises the number of steps for all ants to traverse the network?
  * How to derive a path-set composed of the shortest possible paths?
* How to distribute ants across the optimal pathset to achieve the minimum traversal steps?

In the following sections, we will gradually build on our solution with the following topics:
* Maximum flow problem
* Edmonds-Karp algorithm
* Modifications to Edmond-Karp
* Data structure
* Further optimisations

## Maximum flow problem
We begin by considering the [Maximium flow problem](https://en.wikipedia.org/wiki/Maximum_flow_problem): _finding the set of paths through a "transportation" network that maximises flow-through_. 

In our ant farm problem, we have a network connecting a **##start** room and an **##end** room. The network is composed of interconnected **rooms** and **links** (a.k.a, edge. connecting any two rooms). Each **room** of the network has a capacity of **one** ant. Assuming a steady state condition, find the maximum flow from **##start** to **##end** up to **N** number of ants.

However, solving the max-flow problem is not sufficient for deriving the optimal ant-farm traversal problem. The max-flow problem yields a network with augmented **flows**, and a maximum **value of flow**. This does not guarantee paths with minimum steps for **N** ants to traverse the network. The following questions are not addressed by the Max flow problem:
* How is each path the shortest possible path?
* What flow state in the network gives a shortest path-set with the minimum number of steps for **N** ants to to traverse?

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

### Towards an algorithm
**Greedy Algorithm**
* Start with flow = 0 for each **edge**
* While (there exists an augmenting path)
    * Find a path **P** from **##start** to **##end** where each edge has 0 flow (f(e) == 0)
		* Accumulate flow value in network
    * **Augment** flow along path **P**

The greedy algorithm will be able to achieve the resulting max flow in the diagram above.

**Why the greedy algorithm fails?**

Once the greedy algorithm increases flow on an edge, it never descreases it. Consider the network below:
* The unique max flow should have two paths:
    * Start -> B -> A -> D -> End
	* Start -> C -> F -> E -> End
* The greedy algorithm may choose:
    * Start -> B -> E -> End
	* The greedy algorithm will get stuck after the first path
![subject3 network with 1 flow](https://github.com/Caruychen/image_media/blob/main/lem-in/Lem-in%20diagrams-4.jpg)

>Bottom line: Algorithm needs to be able to "backtrack"

We need a mechanism to "reverse" the edge, by creating an implicity **residual capacity**
![residual flow diagram](https://github.com/Caruychen/image_media/blob/main/lem-in/Lem-in%20diagrams-5.jpg)

The [**Ford-Fulkerson**](https://en.wikipedia.org/wiki/Ford–Fulkerson_algorithm) augmenting path algorithm incorporates this kind of mechanism:
* Start with flow = 0 for each **edge**
* While (there exists an augmenting path)
    * Find a path **P** in the **residual network**
    * Accumulate flow value in network
    * **Augment** flow along path **P**

A key property of the **Augment** function is that it will reverse the **flow** f(e), should the edge already contain a flow.
* If f(e) == 0
    * Set f(e) = 1
    * Set edge_to direction to augmented "to" direction
* If f(e) == 1
    * Set f(e) = 0

## Edmonds-Karp algorithm
The [Edmonds-Karp algorithm](https://en.wikipedia.org/wiki/Edmonds–Karp_algorithm) is identical to the Ford-Fulkerson algorithm, except that it defines the search order when finding the augmenting path. We implement a [Breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search) which finds the shortest path that has available residual capacity.

So the general algorithm below is the same as before.
* Start with flow = 0 for each **edge**
* While (there exists an augmenting path)
    * Find a path **P** in the **residual network**
    * Accumulate flow value in network
    * **Augment** flow along path **P**

However, the algorithm to answer the question **there exists an augmenting path** uses a Breadth First Search alogorithm.

### Arriving at the final algorithm
The above Edmonds-Karp solves the Maximum flow problem, and finds the **shortest paths**. However, we are in search of a **flow state** in the Network, and the resulting **path-set** wherein the number of steps for ants to traverse the network is minimised.

We derive modifications to the algorithm to achieve the following:
* Find the optimum **flow** in the Network for a given **N** number of ants to traverse in the fewest steps possible.
* Derive the flow-network into a pathset, and find the optimal distribution of ants across the pathset for traversal.

## Modifications to Edmonds-Karp
* Start with flow = 0 for each **edge**
* While (there exists an augmenting path)
    * Find a path **P** in the **residual network**
    * **Augment** flow along path **P**
	* Derive a **pathset** from flow Network
* Assign ants to path set

## Data Structure

## Further optimisations
