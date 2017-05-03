[Code](https://github.com/owen-griffiths/Experiments/tree/master/FloydWarshall)

This is a Java implementation of the Floyd Warshall algorithms, with a path tracking modification. See [Wikipedia](https://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm) for a description of how this works.

The code consists of an IntelliJ project, which utilizes Apache Commons library for:
* Command line parsing
* CSV input file parsing
* Generic Pair class

The Floyd Warshall algorithm is useful for calculating a large batch of paths, and specifically the best paths between all Origin, Destination pairs (OD pairs) in the graph. The complexity of the algorithm is O(N^3), where N is the number of nodes in the graph. The number of arcs doesn't affect the running time. Running time thus grows very quickly with graph size. This implementation with 2,500 nodes takes around 1 minute to calculate the shortest path matrix. A 10X increase in node count will increase the running time by 1000X.

Doing an all destination shortest path tree with Dijkstra has a complexity of O(NlogN + E), which E is the number of arcs in the graph. E is bounded by N^2 (there is no point having multiple arcs between a given OD pair, as only the shortest of these is useful). Doing a full shortest path matrix with Dijkstra has worst case time O(N^3). However, with bounded average out degree (ie average node has only 10 out arcs irrespective of how many nodes are in the graph), the complexity of a single tree is O(N log N), and the complexity of the full matrix is (N^2 log N). This is often the case. For example, a road network will have similar average out degree whether it is limited to a city, or a nationwide graph.

Thus, in many networks a Dijkstra implementation will have significantly better performance on large graphs. Floyd Warshall has the advantage of being a much simpler algorithm to implement.
