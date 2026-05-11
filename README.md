# 🧩 Maze Solver — Algorithms Final Project

> A C++ implementation of classic graph traversal algorithms applied to maze solving, featuring an interactive web frontend and a colour-coded console application.

---

## 🚀 Overview

This project solves mazes using three fundamental graph traversal algorithms implemented from scratch in C++. The maze is modeled as a 2D graph where each passable cell is a node and each connection between adjacent cells is an edge — enabling direct application of classical Computer Science algorithms.

The project includes two frontends:
- **Console App** — colour-coded terminal output with animated path tracing
- **Web App** — interactive browser-based visualizer with real-time animation

---

## ⚙️ Algorithms Implemented

| Algorithm | Strategy | Data Structure | Shortest Path? | Time | Space |
|-----------|----------|----------------|:--------------:|------|-------|
| DFS — Recursive | Explore deep, backtrack on dead ends | Call Stack | ✗ | O(V+E) | O(V) |
| DFS — Iterative | Same as recursive, avoids stack overflow | `std::stack` | ✗ | O(V+E) | O(V) |
| BFS | Explore level by level | `std::queue` | ✅ Yes | O(V+E) | O(V) |

> **V** = total cells · **E** = passable connections (≤ 4V)

---

## 🗺️ Maze Format

Mazes are represented as 2D character grids:

```
#######
S     #
#### ##
#      
## ### 
#    E#
#######
```

| Character | Meaning |
|-----------|---------|
| `#` | Wall |
| ` ` | Passable cell |
| `S` | Start |
| `E` | Exit |
| `*` | Solution path |

---

## 🖥️ How to Run (C++ Console)

**Requirements:** C++17 · g++ compiler

```bash
# Compile
g++ -std=c++17 -O2 -o maze_solver maze_solver.cpp

# Run
./maze_solver          # Linux / macOS
maze_solver.exe        # Windows
```

**Menu options:**
1. Select a predefined maze
2. Enter a custom maze
3. Show complexity analysis table
0. Exit

---

## 🌐 How to Run (Web Frontend)

No installation needed — just open `index.html` in any browser:

```
Double-click index.html → opens in Chrome / Firefox / Edge
```

**Features:**
- 🎨 Neon-themed animated maze grid
- ▶️ Watch the algorithm explore cell by cell in real time
- ⚡ Adjustable animation speed
- 📊 Live stats — visited cells, path length, elapsed time
- 🔄 Switch between DFS and BFS instantly
- 5 built-in mazes including a no-solution case

---

## 📁 Project Structure

```
maze_solver/
├── maze_solver.cpp       ← C++ source (all 3 algorithms + console UI)
├── index.html            ← Web frontend (no dependencies)
└── README.md
```

---

## 📚 Key Concepts

- **Graph Modeling** — Representing a 2D grid as an adjacency graph
- **Backtracking** — DFS path reconstruction via call stack unwinding
- **BFS Optimality** — Why BFS always finds the shortest path in unweighted graphs
- **Complexity Analysis** — Time and space bounds for each algorithm

---

## 🔮 Future Work

- A\* search algorithm with heuristic cost function
- Weighted mazes with Dijkstra's algorithm
- Random maze generation (Recursive Backtracking / Prim's)
- SFML graphical desktop interface
