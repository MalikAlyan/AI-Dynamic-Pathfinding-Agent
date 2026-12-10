# AI-Dynamic-Pathfinding-Agent

A pygame-based visualizer for comparing A* and Greedy Best-First 
Search (GBFS) on a customizable grid with dynamic obstacle spawning.

## Requirements
- Python 3.8+
- pygame

## Installation
pip install pygame

## How to Run
python main.py

## Controls
| Input          | Action                  |
|----------------|-------------------------|
| Left Click     | Place / Remove Wall     |
| Right Click    | Move Start Node         |
| Middle Click   | Move Goal Node          |

## Features
- A* Search (optimal, uses g + h)
- Greedy BFS (fast, uses h only)
- Manhattan and Euclidean heuristics
- Dynamic obstacle spawning with replanning
- Real-time metrics: nodes visited, path cost, time (ms)

## Screenshots
| A* | Greedy Best-First Search |
|---|---|
| ![A* best case](Astar_best_case.png) | ![GBFS best case](GBFS_best_case.png) |
| ![A* worst case](Astar_worst_case.png) | ![GBFS worst case](GBFS_worst_case.png) |

## Project Structure
| File | Responsibility |
|---|---|
| `grid.py` | Grid model, walls, start/goal nodes and dynamic obstacle spawning |
| `algorithms.py` | A*, Greedy Best-First Search, heuristics and path reconstruction |
| `metrics.py` | Nodes visited, path cost and execution time tracking |
| `visualizer.py` | pygame rendering, buttons and mouse interaction |
| `main.py` | Entry point: grid size input and launch |

## Author
Alyan Riaz, BS Computer Science, FAST-NUCES (Artificial Intelligence course project)
