# First Part
  # Graph and Algorithems:

 the first part is creating the graph, and the functions which are used on it, all of which was made in Ex2, and explained in detail at Ex2 Task.<br>
# Algorithem:
# isConnected:
- This function check if a graph is strongly connected (if there is a path from each node to each node). - The algorithm checks the first BFS to mark if all the nodes were visited, then reverse all the edges of the nodes and set visited tag of them to nonvisited and proceed a final BFS. If at the end all the nodes are visited then the graph is connected.

# shortestPathDist & shortestPath:

- The function uses Dijkstra Algorithm method to calculate the distance.
both function use a shared calculating methods: 'distanceInit' and 'ShortestDistAid' which make the calculations and returns an
object which contains all the data, including both distance and path.

- how it works: both shortestPathDist and shortestPath calls to 'distanceInit' whose puprpose is to initialize all the data
that required for the Dijkstra calculation with 'src' and 'dest' parameters - which are keys of nodes.
in addition 'distanceInit' creates an array for every nodes, which its index is the nodes keys that is called 'allDists'.
the content of every array cell is the current lowest distance from the source to every node.
At the initilization - every cell in the array except the source cell is set to Integer.MAX_VALUE - meaning infinity, meaning
that at the moment of the initilization, we have yet to discover any route from source to any other node.
the cell of the source index in the distance array is set to 0, as the distance from every node to itself is 0.
'distanceInit' also creates indexesArray - which purpose is to store at every sell, the key of the node which came before it
at the shortest possible path. at the initialization every cell in the array is set to the index itself.
finally, 'distanceInit' sets all tags to 1 - means every node is not yet visited.
the 'distanceInit' sets the data, and then call to 'ShortestDistAid'.

- 'ShortestDistAid' functions begins with the given source key node, its first actions are: a. create priority queue which stored the nodes based on the distance that required to get to that node - the shorter the distance - the matching target node will be extracted earlier.
b. set the node's tag to '2' - means we visited it.

- The function then proceed to check every node that the source node is directly can get into - meaning there is an edge from
source node to every target node. it does that by using EdgeIter(src) on 'directeweightedgraph' class.
for every target node visited - its cell at 'allDists' is updated to the distance from the source to target, its cell at 'indexesArray' is updated to source node's key.
the target's keys are inserted to the priority queue based on the distances to those target nodes.

- when all edges were visitted from source node - we extract the first element from the priority queue, which is the key of the node with the lowest distance stored - that node becomes the new source node to be checked.

- the function then begins doing the same action on the second source key node - the node's tag is set to 2 (visited) and iterates the edges coming out from that node. then it checked all nodes whose tags is set to 1 (and ignores the nodes whose tags are
set to 2), and if it finds new, shorter distance to the unvisited nodes - it updates, or reupdates them, and accordingly inserting
the values at the priority queue.

- at some points, after enough iteration - one of the 2 conditions is assured: a: we ran out of unvisited nodes while the destination node reamines unreached, meaning its impossible to get to it. in this case the returned distance valued is -1, and the returned path is null, as there are no distance and path.
b: the destination node becomes the source node - it means that when get to it - according to the Dijkstra algorithm the path and
the distance that were found to get to the destination - is indeed the most optimal.<br>
at this point the function checks the indexesArray of the sell of the destination's index - and takes the value - the node that
sent the edge that reached the destination node. then it does the same action in a loop until it reaches back to the source node.<br>
that way we can create the route that were used to get from the source node to the destination node.
at the end of the function - relevant data is returned and the function finishes running.

- Returned data: the calculating functions return an object of the class 'DistanceReturnedData' - which is a designated class whose purpose is to store both the found distance as double, and the formed List of the path that was found. these data members are the values that returned to 'shortestPathDist' and 'shortestPath' respectively. in addition - there is a third function that called 'getBothDistanceAndPath' which returns both distance and path with a single calculation. - The complexity of the 'shortestPathDist' and 'shortestPath' using Dijkstra Algorithm is O(|E|) - as the algorithm in the worst case checks every possible edge in the graph.

# center:
- in the function center, we are looking for node whose maximum distance to any other node - is the lowest of all the nodes. for that the general idea is to check every node, take from each one the highest distance to all other nodes (the minimum distance to each node), and from all maximum distances found - we take the lowest distance. the node with that lowest distance - is the center of the graph.

- how it works: first, we initialize variable that called "currentMaxDistance" whose purpose is to store the maximum distance obtained from every node.
then, we take at the first possible node, and we use the 'distanceInit' and 'ShortestDistAid' that the checked node is given as source input. however, this time there is no destination input (the destinatation input is -1), the reason for that is that we are not looking for the distance to a specific node, but generally find the maximal possible distance, to any node.<br>
a third parameter is also sent called 'key', at the first node checked the key value is 0. its purpose is to store the minimal highest
distance found to that point. at the first node check the key parameter is not yet used.
as the first node recieve the returned distance data from the 'ShortestDistAid' distance calculation, the returned value will be set as 'key', that value will be used for the second node distance check.<br>
at the second node run of 'ShortestDistAid' - it is possible that the maximum distance will be greater than 'key' - the maximum distance possible found at the first node's run. and it is possible that the greater distance can be found before the 'ShortestDistAid' function is finished, if that the case - we know for sure that the second node is definetly not the center, and we immediately stop the 'ShortestDistAid' calculation, and proceed to check the next node. that methods result is saving time for the calculation.<br>
if after we check another node, and the returned result is lower than 'key', then key will be the new returned result for next nodes calculations. -the function ends when all nodes were checked, the the returned result is the node which gave us the 'key' - the lowest of the maximums of distances.<br>
the running time is the amount of nodes * the run time of each Dijkstra calculation = O(|V| * |E|). the "key method" however can decrease some of the total running time.

# tsp:
- The tsp - traveling salesman's problem purpose is to find the shortest route which goes trough every city a least once. in the graph - we need to find a path that goes trough every node that was included on input, and if needed - we can use other no cities node to find the graph.<br>
Before discussing the function itself, it's important to note that the "brute force" method - checking every possible premutation of the input is not viable for large number of cities, that is because the running time of such methos is O(n!).<br>
Dynamic programming is also not viable in this situation, that is because we can use nodes multiple times, which makes the table creating of "subproblem" route - too costly as there are too many subproblems.<br>
thus - we are resorted to use the greedy algorithm method - which its result is not necessary the lowest of result, however: <br>
a: it will guarantee lower than average route's distance of all possible combinations.<br>
b. it will run in plausible running time for large inputs.
therefore - we used greedy algorithm for tsp.<br>
How the algorithm works: Lets assume the input is: "A,B,C,D,E" (every letter represents a node).
first - we will take 'A' and puts it in a new list. then we will take B, and we will check A->B, and B->A. and we take the option which gives us the lower distance. lets assume B->A was selected. before checking 'C' node - we check the path of B-> with 'shortestPath'. if, for example - the shortest path is B->D->A, it means that from 'B' to 'A' we pass through another city in the input. so we can eliminate 'D' from the input list, and add it at the result list between 'A' and 'B' and for now the output list will be "B, D, A". next - we check the next un-used city in the input list - 'C'. we check all possible combinations: C->B->D->A, B->C->D->A, B->D->C->A, B->D->A->C. lets assume B->C->D->A path was found to be the shortest. we will check all B->C, C->D, D->A paths to see if the remaining city 'E' is located in any of the paths. if so - we insert it at the right place, like the way we inserted 'C', then it means we found the path. else - we do the same calculation with E city.<br>
If with any of the calculations - 'shortestPath' will return null for every premutation of given city, it means there is no possible path that goes through every city and the function will return null.<br>
This calculation will assure relatively low distance result for path, if exists.

# Graph Design
- the graph is implemented with 3 HashMaps:
- the first - Node Hashmap, which with given Integer key - will retrieve the matching node.
- secondly - Edge Hashmap, which with given key - will retrieve the matching node.
however, with the edge Hashmap the key is not an integer, but an object of the class "HashIndex", which is made from source node's key, and destination node's 
key.<br>
the combination of the source and destination keys will retrieve the matching edge.
the third hashmap is a hashmap of hashmaps: in the graph's implemination we need to be able to quickly iterate not only all edges, but also all the edges
coming out from every node.<br>
the solution was creating a hashmap of hashmaps - the outer hashmap key is the source node's key. and the value is an inner hashmap.
within each inner hashmap - the key is the destination node's key, and the value is the HashIndex object whiched is used as the key for the second hashmap.
this implemenations will allow us to quickly iterate both all edges, and also all edges belonging to a certain source node.