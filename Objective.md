Given **N** number of ants, and data describing the **rooms** and **links** in an ant farm, our program must find the quickest way to get **N** ants across the farm.

The **quickest way** means the solution that takes the **least number of turns**. A turn is defined as a step from one room to the next.

## Data inputs
The program receives the following data describing the ant farm from the standard output:
* **Number of ants**: Always an integer in the first line.
* **The rooms**: Formatted as follows `[name] [coord_x] [coord_y]`
* **The links**: Formatted as follows `[name1]-[name2]`

There are some additional input types in the data:
* **Commands**: Lines starting with `##` are commands modifying the properties of the line that come right after. Two mandatory commands are:
  * `##start` which signals the entrance
  * `##end` which signals the exit
* **Comments**: Lines are broken by comments which start with `#`. Comments are ignored by the program.

The ant farm input data may look like this:
```
42
##start
1 23 3
2 16 7
#comment
3 16 3
4 16 5
5 9 3
6 1 5
7 4 8
##end
0 9 5
0-4
0-6
1-3
4-3
5-2
3-5
#another comment
4-2
2-1
7-6
7-2
7-4
6-5
#another comment
```

Which corrresponds to the following representation:
```
           _______________
         /                \
 ______[5]----[3]----[1]   |
/              |     /     |
[6]-----[0]----[4]  /      |
\    _________/ |  /       |
 \  /          [2]/_______/
  [7]_________/
						
```

## Problem constraints
There are some basic constraints that our program must account for:
* To be the first to arrive, the ants need to take the shortest path.
* All the ants begin from room **##start**, with the goal of bringing them to room **##end** in as few turns as possible.
  * Each room has capacity of only **1** ant.
* Ants must avoid traffic jams, as well as avoid walking over their fellow ants.
* At each turn, each ant can only be moved once through a link.
* Results must be displeyed on the standard output in the following format:
```
nunmber_of_ants
the_rooms
the_links

Lx-y Lz-w Lr-o
```
**x**, **z**, **r** represent the ants' numbers (going from 1 to number_of_ants) and **y**, **w**, **o** represent the rooms' names.

* It goes without saying, that the algorithm must use the best combination of paths according to the number of ants.
* The algorithm must render within a reasonable time, even in a case with 4000 rooms. 2 or 3 seconds is great, 9 seconds is mediocre, 15 seconds is too much.
