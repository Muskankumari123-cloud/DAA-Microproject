import heapq
import time
class Graph:
def __init__(self, vertices):
self.V = vertices
self.graph = [[] for _ in range(vertices)] # adjacency list
self.edges = [] # for Bellman-Ford
# Add edge (u -> v with weight w)
def add_edge(self, u, v, w):
self.graph[u].append((v, w))
self.edges.append((u, v, w))
# ------------------------------
# Dijkstra's Algorithm
13
Design and Analysis of Algorithms # ------------------------------
def dijkstra(self, src):
dist = [float('inf')] * self.V
dist[src] = 0
pq = [(0, src)] # (distance, node)
while pq:
current_dist, u = heapq.heappop(pq)
if current_dist > dist[u]:
continue
for v, weight in self.graph[u]:
if dist[u] + weight < dist[v]:
dist[v] = dist[u] + weight
heapq.heappush(pq, (dist[v], v))
return dist
# ------------------------------
# Bellman-Ford Algorithm
# ------------------------------
def bellman_ford(self, src):
dist = [float('inf')] * self.V
dist[src] = 0
# Relax edges V-1 times
for _ in range(self.V - 1):
for u, v, w in self.edges:
if dist[u] != float('inf') and dist[u] + w < dist[v]:
dist[v] = dist[u] + w
E1ITB303
14
Design and Analysis of Algorithms # Check for negative cycle
for u, v, w in self.edges:
if dist[u] != float('inf') and dist[u] + w < dist[v]:
print("Graph contains negative weight cycle")
return None
return dist
# ------------------------------
# Example Usage (Transport Network)
# ------------------------------
if __name__ == "__main__":
# Number of bus stops
V = 6
g = Graph(V)
# Add routes (u, v, distance)
g.add_edge(0, 1, 4)
g.add_edge(0, 2, 2)
g.add_edge(1, 2, 5)
g.add_edge(1, 3, 10)
g.add_edge(2, 4, 3)
g.add_edge(4, 3, 4)
g.add_edge(3, 5, 11)
source = 0
# ------------------------------
# Dijkstra Execution
# ------------------------------
start = time.time()
dijkstra_result = g.dijkstra(source)
E1ITB303
15
Design and Analysis of Algorithms end = time.time()
print("Dijkstra Shortest Distances:")
for i in range(V):
print(f"Stop {source} -> Stop {i} = {dijkstra_result[i]}")
print("Time taken (Dijkstra):", end - start)
E1ITB303
# ------------------------------
# Bellman-Ford Execution
# ------------------------------
start = time.time()
bellman_result = g.bellman_ford(source)
end = time.time()
print("\nBellman-Ford Shortest Distances:")
if bellman_result:
for i in range(V):
print(f"Stop {source} -> Stop {i} = {bellman_result[i]}")
print("Time taken (Bellman-Ford):", end - start)





Output:-
Dijkstra Shortest Distances:
Stop 0 -> Stop 0 = 0
Stop 0 -> Stop 1 = 4
Stop 0 -> Stop 2 = 2
Stop 0 -> Stop 3 = 9
Stop 0 -> Stop 4 = 5
Stop 0 -> Stop 5 = 20
Time taken (Dijkstra): 0.0000xxx
16
Design and Analysis of Algorithms E1ITB303
Bellman-Ford Shortest Distances:
Stop 0 -> Stop 0 = 0
Stop 0 -> Stop 1 = 4
Stop 0 -> Stop 2 = 2
Stop 0 -> Stop 3 = 9
Stop 0 -> Stop 4 = 5
Stop 0 -> Stop 5 = 20
Time taken (Bellman-Ford): 0.0000xxx
