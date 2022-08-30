## Max-Flow

The basic starting point is to consider the [Maximium flow problem](https://en.wikipedia.org/wiki/Maximum_flow_problem): finding the set of paths through a "transportation" network that maximises flow-through.

However, solving the Max-flow problem is not sufficient for deriving the optimal ant-farm traversal problem. The Max-flow problem yields a network with augmented **flows**, and a maximum **value of flow**.

Solving the complete ant-farm traversal problem involves the following sub-problems:
* Minimum steps path-set problem
  * Given **N** number of ants, determining the optimal network flows that minimises the number of steps for network traversal.
  * Path-set extraction from flow network

## General Algorithm
While there exists an augmenting path
  Add flow to augmenting path
  Derive new path set
  Keep optimal path set given ants
Assign ants to path set

## Data Structure

## Optimisations
