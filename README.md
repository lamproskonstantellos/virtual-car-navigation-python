# Virtual Car Navigation

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.9.0-blue.svg)](#)
[![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-blue.svg)](#requirements)
[![Pygame](https://img.shields.io/badge/pygame-2.x-1f425f.svg)](https://www.pygame.org/)
[![Pillow](https://img.shields.io/badge/Pillow-PIL-yellow.svg)](https://python-pillow.org/)
[![Tkinter](https://img.shields.io/badge/GUI-Tkinter-orange.svg)](https://docs.python.org/3/library/tkinter.html)
[![A* Algorithm](https://img.shields.io/badge/algorithm-A*-purple.svg)](#how-it-works)
[![Status](https://img.shields.io/badge/status-academic%20project-lightgrey.svg)](#about-the-project)
[![Grade](https://img.shields.io/badge/grade-10.0%20%2F%2010.0-brightgreen.svg)](#about-the-project)

A 2D urban-traffic simulator that finds the **shortest weighted route** for a
virtual car across a user-built city grid. Built as a team project for the
*Introduction to Computers* course at the **Electrical and Computer
Engineering Department, University of Patras**.

The user designs a city (parks, houses, trees, oil patches, roads), places a
start (car) and a finish (flag), and the application solves the route in real
time using the **A\* pathfinding algorithm** (Hart, Nilsson & Raphael, 1968)
on a weighted bitmap grid.

---

## Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [How It Works](#how-it-works)
- [Tile Reference](#tile-reference)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running the App](#running-the-app)
- [Controls & Workflow](#controls--workflow)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Authors](#authors)
- [Credits](#credits)
- [License](#license)

---

## About the Project

**Course:** Introduction to Computers
**Department:** Electrical and Computer Engineering (ECE)
**Institution:** University of Patras
**Period:** October 2019 – January 2020
**Final grade:** **10.0 / 10.0**

The brief was to model urban traffic as a graph-theory problem and produce an
interactive application that visualises a shortest-path search. The city is
represented as a grid, each cell is a graph node, and movement cost is a
function of the tile placed on that cell. The car traverses the grid by
following the path returned by A\*, animated in real time with a live timer.

## Features

- **Interactive grid editor** with a sidebar tile palette.
- **Configurable grid size** (chosen from the in-game *Options* menu).
- **Multiple tile types** with different navigation costs: park, house, tree,
  oil patch, road.
- **Start/finish placement** with a car and a flag tile.
- **A\* pathfinder** that minimises total weighted path cost.
- **Animated car movement** with directional sprite rotation (up / down /
  left / right) and a slow-down effect when crossing oil patches.
- **Live timer** during navigation and a "No path found" indicator when the
  destination is unreachable.
- **Reset / erase** button to clear the grid and start over.
- **Stand-alone A\* module** (`astar.py`) with a CLI demo via
  `python astar.py`.

## How It Works

1. The Pygame **main menu** (`menu.py`) lets the user pick a grid size, view
   instructions and credits, then launches the editor.
2. The **Tkinter grid editor** (`main.py`) renders an *N × N* grid of road
   tiles. The user paints tiles from the sidebar palette and places a car
   (start) and a flag (finish).
3. When the user presses **Start**, the editor's internal matrix `A` is
   converted into a weighted maze `C` and handed to `astar.astar(...)`:
   - Empty road cells become weight **1** (passable).
   - Houses, trees and parks become weight **0** (walls).
   - Oil patches stay at weight **4** (passable, but four times more costly,
     and the car visibly slows down when crossing them).
4. **A\*** (`astar.py`) expands nodes by lowest `f = g + h` cost (`g` = cost
   so far, `h` = Manhattan-style heuristic to the goal) using 4-directional
   neighbours and returns the optimal cell sequence.
5. The car animation walks the returned path cell-by-cell, rotating the car
   sprite to match the direction of travel while the timer updates every
   frame.

## Tile Reference

| Tile        | Sidebar palette        | In-grid effect                              | A\* weight |
|-------------|------------------------|---------------------------------------------|------------|
| Road        | (default background)   | Free to traverse                            | 1          |
| Park        | `park palette`         | 3×3 block, impassable                       | 0 (wall)   |
| House       | `house palette`        | Single-cell building, impassable            | 0 (wall)   |
| Tree        | `tree palette`         | Single-cell obstacle, impassable            | 0 (wall)   |
| Oil patch   | `oil palette`          | Slippery, slows the car down                | 4          |
| Car (start) | car icon (green box)   | Route start; only one allowed               | start node |
| Flag (end)  | flag icon (red box)    | Route end; only one allowed                 | goal node  |

Re-clicking a placed tile with the same tool (or with no tool selected)
removes it. The **Start** button appears only after both a car and a flag
are placed.

## Requirements

- **Python 3** (tested with 3.11 / 3.12; should work on any reasonably recent
  Python 3 release with a working **Tk** installation)
- Standard-library **Tkinter** (ships with most CPython distributions; on
  Debian/Ubuntu: `sudo apt install python3-tk`)
- The following PyPI packages (see [`requirements.txt`](requirements.txt)):
  - [`pygame`](https://www.pygame.org/) – main menu rendering & event loop
  - [`Pillow`](https://python-pillow.org/) – sprite loading, resizing and
    rotation

## Installation

Clone the repository and install the dependencies from inside the project
folder:

```bash
git clone https://github.com/lamproskonstantellos/virtual-car-navigation-python.git
cd virtual-car-navigation-python
python -m pip install -r requirements.txt
```

> **Linux note:** if you get `ModuleNotFoundError: No module named 'tkinter'`,
> install Tk via your package manager (e.g. `sudo apt install python3-tk`).

## Running the App

From the project root:

```bash
python main.py
```

To try the bare A\* implementation on the built-in demo maze and print the
solution to the terminal:

```bash
python astar.py
```

## Controls & Workflow

1. From the **main menu** open *Options* and enter the desired grid size (any
   whole number; 10 is the default). Press **Enter** or **Esc** to return.
2. Click **Start** on the main menu to open the grid editor.
3. In the editor:
   - Click a tile in the **right-hand palette** (park / house / tree / oil)
     to select it; its border turns red.
   - Click anywhere on the grid to place the selected tile.
   - Click an already-placed tile (with the same tool or with no tool
     selected) to remove it.
   - Click the **car** icon (green box) then a cell to place the **start**.
   - Click the **flag** icon (red box) then a cell to place the **finish**.
   - Click the **reset** icon to clear the grid.
4. Once both the car and the flag are placed, a **Start** button appears.
   Click it to run A\*: the car will animate along the optimal path and a
   live timer will display the elapsed travel time. If no path exists, a
   red *"No path found"* label is shown.

## Project Structure

```
virtual-car-navigation-python/
├── astar.py             # Stand-alone A* pathfinding implementation
├── main.py              # Tkinter grid editor, animation loop, A* wiring
├── menu.py              # Pygame main menu, options/help/about screens
├── config.py            # Colours, fonts, help & about text
├── sprite_names.txt     # List of sprite filenames loaded at startup
├── requirements.txt     # PyPI dependencies (pygame, Pillow)
├── img/                 # Menu button images (start, options, help, …)
├── sprites/             # In-grid sprites (car, flag, house, tree, oil, …)
├── LICENSE              # MIT License
└── README.md
```

## Tech Stack

- **Language:** Python 3
- **GUI – menu:** [Pygame](https://www.pygame.org/)
- **GUI – grid editor & animation:** Tkinter (standard library)
- **Image processing:** [Pillow (PIL)](https://python-pillow.org/)
- **Algorithm:** A\* search on a 4-connected weighted grid

## Authors

Team project by students of the *Electrical and Computer Engineering*
Department, University of Patras:

- Alkinoos Alyssadrakis
- Michael Kaipis
- Lampros Konstantellos
- Myrto Lagou
- Nickolas Perreas
- Kyriakos Stratakos

## Credits

- A\* algorithm adapted from Nicholas Swift's tutorial:
  <https://medium.com/@nicholas.w.swift/easy-a-star-pathfinding-7e6689c7f7b2>
- Original A\* paper: Peter Hart, Nils Nilsson and Bertram Raphael, *"A Formal
  Basis for the Heuristic Determination of Minimum Cost Paths"* (1968).

## License

This project is released under the **MIT License** – see the
[`LICENSE`](LICENSE) file for the full text.
