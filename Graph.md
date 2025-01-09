# construct
if the node is from 0 to n-1. n nodes.
```java
// construct graph
List<Integer>[] graph = new ArrayList[n];  // [null, null, ..., null]
Arrays.setAll(graph, i -> new ArrayList<>()); // [[], [], ..., []]
```
