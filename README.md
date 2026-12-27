# Spain Route Finder

A Java desktop app that finds the shortest route between 20 Spanish cities using Dijkstra's algorithm. The graph, hash map, hash set and linked list are all written from scratch, with no Java Collections.

![Vigo to Barcelona route](screenshot.png)

## Features

- Enter two city codes to get the route, each step and the total distance in miles
- The chosen route is highlighted on the map
- Click a city to see a photo of it

## Run it

You need Java 8 or later. From the project folder:

```bash
javac *.java
java Runner
```

Type two city codes shown on the map, such as `VGO` and `BCN`, then press **get directions**.

## Files

| File | Purpose |
|---|---|
| `Runner.java` | Starts the app |
| `Screen.java` | Map, controls and city data |
| `Graph.java` | Weighted graph of cities and roads |
| `Dijsktra.java` | Shortest-path search |
| `MyHashMap.java`, `MyHashSet.java`, `DLList.java`, `Node.java`, `Pair.java` | Data structures |
| `Location.java` | A city's name, code, map position and photo |
