## Max-Flow

The basic starting point is to consider the [Maximium flow problem](https://en.wikipedia.org/wiki/Maximum_flow_problem): finding the set of paths through a "transportation" network that maximises flow-through.

However, solving the max-flow problem is not sufficient for deriving the optimal ant-farm traversal problem. The max-flow problem yields a network with augmented **flows**, and a maximum **value of flow**.

Solving the complete ant-farm traversal problem involves the following sub-problems:
* Deciding the optimal flow state of the network
  * Given **N** number of ants, what set of flow paths (path-set) through the network minimises the number of steps it takes for all ants to traverse the network?
* How to distribute ants across the pathset to achieve the minimum traversal steps?

## General Algorithm
While there exists an augmenting path
  Add flow to augmenting path
  Derive new path set
  Keep optimal path set given ants
Assign ants to path set

## Data Structure

## Optimisations
