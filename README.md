# Path Atlas – Dijkstra Visualizer
Interactive weighted graph, selectable origin and destination, stepwise relaxation and final path. Uses vanilla JS and SVG, with a pure algorithm module and Node tests. Graph is synthetic, not real navigation.

Run: `python3 -m http.server 8000`, then visit http://localhost:8000. Tests: `node --test graph.test.mjs`.

Algorithm: select the closest unsettled vertex, relax adjacent edges, record predecessor, and reconstruct the shortest path. This simple implementation is O(V² + VE) because it scans edges on each iteration; a heap and adjacency lists optimize larger graphs.
