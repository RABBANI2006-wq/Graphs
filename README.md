# Graphs
# 📊 Graph Data Structure – Java

![Java](https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=java)
![Data Structure](https://img.shields.io/badge/Data%20Structure-Graph-blue?style=for-the-badge)
![Algorithms](https://img.shields.io/badge/Algorithms-BFS%20%7C%20DFS-green?style=for-the-badge)

## 📌 Overview

This project implements the Graph data structure using Java and an Adjacency List representation. It demonstrates how vertices and edges are connected and how graph traversal algorithms work using Breadth-First Search (BFS) and Depth-First Search (DFS).

## ✨ Features

- 🔗 **Add Edge:** Connect two vertices in the graph.
- 📋 **Display Graph:** Display the adjacency list representation.
- 🔍 **BFS Traversal:** Visit vertices level by level using a queue.
- 🌳 **DFS Traversal:** Explore vertices deeply using recursion.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Programming Language |
| ArrayList | Adjacency List |
| Queue | BFS Traversal |
| LinkedList | Queue Implementation |
| Recursion | DFS Traversal |

## ⚡ Time Complexity

Let V represent the number of vertices and E represent the number of edges.

| Operation | Time Complexity |
|---|---|
| Add Edge | O(1) |
| Display Graph | O(V + E) |
| BFS | O(V + E) |
| DFS | O(V + E) |

## 📂 Project Structure

```text
Graphs/
│
└── Graph.java
```

## ▶️ How to Run

**Step 1: Compile the Java program**

```bash
javac Graph.java
```

**Step 2: Execute the program**

```bash
java Graph
```

## 💡 Sample Output

```text
Graph:
0 -> [1, 2]
1 -> [0, 3, 4]
2 -> [0, 4]
3
