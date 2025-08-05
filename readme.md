# 🧩 Computer Network Project (C, Year 1 - Advanced Programming)

A modular C project developed as part of a **first-year Computer Science course**: *Advanced Programming in C*. The project simulates a computer network of `n` computers, builds a weighted undirected graph from user input, calculates a Minimum Spanning Tree using **Prim's algorithm**, computes paths from a root node to all others, and allows querying a route between any two computers.

---

## ✅ Features

- ⚖️ **Graph building** from user input (Task 1)
- 📊 **Minimum Spanning Tree (MST)** using Prim's algorithm (Task 2)
- 🧩 **Path reconstruction** from root to all nodes (Task 3)
- ⏩ **Path query** between any two nodes using DFS (Task 4)
- ♻️ Full memory cleanup on exit

---

## 📁 Project Structure

Each task is implemented in a separate module with `.c` and `.h` files:

| File          | Purpose                                    |
| ------------- | ------------------------------------------ |
| `main.c`      | Main driver: runs all 4 tasks step-by-step |
| `network.c/h` | Task 1: Build graph from input             |
| `prim.c/h`    | Task 2: Calculate MST using Prim           |
| `paths.c/h`   | Task 3: Build paths from root              |
| `routing.c/h` | Task 4: Find and print path between nodes  |
| `free.c/h`    | Frees all memory                           |
| `base.h`      | Shared structs and typedefs                |

---

## 🔧 Compilation (via CLion / CMake)

Make sure your `CMakeLists.txt` contains:

```cmake
cmake_minimum_required(VERSION 3.10)
project(NetworkProject C)

set(CMAKE_C_STANDARD 99)

add_executable(NetworkProject
    main.c
    network.c
    prim.c
    paths.c
    routing.c
    free.c
)
```

Note: If your CLion project contains a default main.cpp file, make sure to remove it and use your actual main.c instead.

---

## ▶️ How It Works

1. **Task 1: Network Building**

   - Reads number of computers and connections
   - Builds adjacency lists sorted by neighbor ID

2. **Task 2: Prim's Algorithm**

   - Builds MST starting from node 0
   - Uses a candidate list as a priority queue

3. **Task 3: Build Paths**

   - For each node, reconstructs path from root (node 0) using parent array

4. **Task 4: Query Path**

   - Prompts user for two computers
   - Uses DFS on path trees to find and print the route

---

## 🚀 Sample Run

```
Enter number of computers: 5
Enter number of connections: 6
Connection: 0 1 3
Connection: 0 2 5
Connection: 1 2 1
Connection: 1 3 4
Connection: 2 3 2
Connection: 3 4 6

Enter source and destination: 0 4
Path: 0 -> 1 -> 2 -> 3 -> 4
```

---

## ♻️ Memory Management

The program uses `malloc` to build all adjacency lists and path structures. All memory is freed at the end via `free.c`.

---

## 📚 Technologies

- Language: **C**
- IDE: **CLion**
- Build system: **CMake**
- Concepts: Graphs, DFS, MST (Prim), Dynamic Memory

---

## 👨‍💻 Author

**Ben Pitkovsky**

Developed as part of the first-year course *"Advanced Programming in C"* in the Computer Science B.Sc. program.

