# construct
if the node is from 0 to n-1. n nodes.
```java
// construct graph
List<Integer>[] graph = new ArrayList[n];  // [null, null, ..., null]
Arrays.setAll(graph, i -> new ArrayList<>()); // [[], [], ..., []]
```
```java
        // Step 1: Create adjacency list for the graph
        ArrayList<ArrayList<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) {
            adj.add(new ArrayList<>());
        }
```
