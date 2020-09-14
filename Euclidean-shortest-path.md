https://en.wikipedia.org/wiki/Euclidean_shortest_path

|       |
|:-----:|
| <img src="https://upload.wikimedia.org/wikipedia/en/0/0d/Euclidean_Shortest_Path_KernelCAD_Screenshot.jpg" width="300"> |
| Example of a shortest path in a three-dimensional Euclidean space |

The Euclidean shortest path problem is a problem in computational geometry: given a set of polyhedral obstacles in a Euclidean space, and two points, find the shortest path between the points that does not intersect any of the obstacles.

In two dimensions, the problem can be solved in polynomial time in a model of computation allowing addition and comparisons of real numbers, despite theoretical difficulties involving the numerical precision needed to perform such calculations. These algorithms are based on two different principles, either performing a shortest path algorithm such as Dijkstra's algorithm on a visibility graph derived from the obstacles or (in an approach called the continuous Dijkstra method) propagating a wavefront from one of the points until it meets the other.