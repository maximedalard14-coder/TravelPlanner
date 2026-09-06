# TravelPlanner — Travel Route Planner & Visualizer
 
**Course Project (PROG2) — Group 25**
**Authors:** Alexander, Luka & Maxime
 
An interactive desktop application built with **Java** and **JavaFX** for creating, visualizing, and calculating travel routes between cities on a custom map image.
 
---
 
## Contents
 
- [About the project](#about-the-project)
- [Features](#features)
- [Architecture](#architecture)
- [Design patterns & OO principles](#design-patterns--oo-principles)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Usage](#usage)
- [File format](#file-format)
- [Tests](#tests)
- [Tech stack](#tech-stack)
---
 
## About the project
 
TravelPlanner lets the user build their own network of cities on top of a custom background image (e.g. a map), connect the cities with routes (name + price), and then search for a path between two cities using either **DFS** (Depth-First Search) or **BFS** (Breadth-First Search). The result is displayed as the complete route, including every intermediate stop.
 
The entire network is persistent — the whole map (cities, positions, connections, and background image) can be saved to and loaded from a text file, so work can easily continue at a later time.
 
## Features
 
- Custom background image — load any image to use as a map
- Create, move, and remove cities directly in the interface
- Connect and disconnect routes between cities, with name and price
- Find a path with DFS or BFS — shows the full route with all stops and total price
- Save and open projects as text files, including a confirmation dialog for unsaved changes
- Fully interactive interface (drag-and-drop cities, dialogs for input/output)
## Architecture
 
The project is split into two Maven modules to separate business logic from presentation:
 
```
┌─────────────────────────┐        ┌──────────────────────────┐
│         backend         │        │            gui            │
│  (Graph & business logic)│◄───────│   (JavaFX interface)       │
└─────────────────────────┘        └──────────────────────────┘
```
 
- **`backend`** — contains all domain logic: the graph structure (`Graph`, `ListGraph`), nodes (`City`), edges (`Edge`/`EdgeImpl`), search algorithms (`BFSPathFinder`, `DFSPathFinder`), and the application model (`TravelModel`) that ties everything together, including save/load functionality.
- **`gui`** — contains everything visual: `Gui` (main window and menu), `Map` (canvas with background image), and `InteractionControl` (all user interaction — clicks, dragging, dialogs).
**Model and view are strictly separated:** `TravelModel` has no knowledge of how anything is drawn — it only manages cities, connections, and file saving. The view (`Gui`, `Map`, `InteractionControl`) knows about `TravelModel` and updates it, but never the other way around.
 
## Design patterns & OO principles
 
| Principle / Pattern | Application in the project |
|---|---|
| **Strategy pattern** | `TravelModel` holds a reference of type `PathFinder<City>`. At runtime, either `BFSPathFinder` or `DFSPathFinder` is assigned, making the search algorithm interchangeable without affecting the rest of the logic. |
| **Programming to an interface** | `Graph`, `Edge`, `Path`, and `PathFinder` are all interfaces — concrete implementations (`ListGraph`, `EdgeImpl`, `PathImpl`) can be swapped out without affecting dependent classes. |
| **Delegation** | `TravelModel` *owns* a `ListGraph` instance (rather than inheriting from it) and delegates all graph operations to it. `InteractionControl` is responsible only for presentation logic and delegates all data handling to `TravelModel`. |
| **Composition** | `ListGraph` internally represents the graph as a `HashMap` (adjacency list) mapping nodes to their edge lists. |
| **Event handling** | Implemented via both inner classes (e.g. drag handling for cities) and lambda expressions, depending on how complex the handler is. |
 
## Project structure
 
```
prog2-inlupp/
├── pom.xml                     # Root POM (multi-module, Java 21)
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/java/se/su/inlupp/
│       │   ├── City.java
│       │   ├── Edge.java / EdgeImpl.java
│       │   ├── Graph.java / ListGraph.java
│       │   ├── Path.java / PathImpl.java
│       │   ├── PathFinder.java
│       │   ├── BFSPathFinder.java
│       │   ├── DFSPathFinder.java
│       │   └── TravelModel.java
│       └── test/java/se/su/inlupp/
│           └── GraphTest.java  # 46 JUnit 5 tests
└── gui/
    ├── pom.xml
    └── src/main/java/se/su/inlupp/
        ├── Gui.java             # Entry point (main), menu and layout
        ├── Map.java             # Canvas with background image
        └── InteractionControl.java  # All user interaction
```
 
## Getting started
 
### Prerequisites
 
- **JDK 21** or later
- **Maven 3.9+**
- JavaFX dependencies are fetched automatically via Maven (version 25)
### Build the project
 
```bash
git clone https://github.com/maximedalard14-coder/TravelPlanner.git
cd TravelPlanner/prog2-inlupp
mvn clean install
```
 
### Run the application
 
```bash
cd gui
mvn javafx:run
```
 
> The application opens in a 1280×720 pixel window.
 
## Usage
 
1. **Choose a map image** — click *"Välj kartbild"* to load any image as the background.
2. **Add a city** — click *"Lägg till stad"*, then click anywhere in the window to place a new city; enter its name in the dialog.
3. **Connect cities** — click *"Koppla städer"* and specify the start/end city, the route name, and the price.
4. **Find a path** — select an algorithm (DFS or BFS) from the dropdown and click *"Hitta väg"*. Enter two cities to see the complete route with all stops and prices.
5. **Remove a city / connection** — via the respective button and a click on the desired object.
6. **Save / Open** — via the *"Options..."* menu, save your entire project to a text file or open a previously saved one. A confirmation dialog appears if you try to close with unsaved changes.
> Note: the interface labels are in Swedish (the original assignment language).
 
## File format
 
The project is saved in a simple, line-based text format:
 
```
<path to background image>
<city name>;<x position>;<y position>
<city name>;<x position>;<y position>
...
---
<city 1>;<city 2>;<route name>;<price>
<city 1>;<city 2>;<route name>;<price>
...
```
 
The first line gives the path to the background image, followed by all cities (name and position) up to the `---` delimiter, and then all connections between cities (each connection is saved only once, regardless of direction).
 
## Tests
 
The backend module has an extensive test suite in `GraphTest.java` with **46 JUnit 5 tests** covering all graph operations: adding/removing nodes, connecting/disconnecting edges, edge weights, iteration, and error handling (e.g. duplicates, non-existent nodes, and negative weights).
 
Run the tests with:
 
```bash
mvn test
```
 
## Tech stack
 
| Technology | Purpose |
|---|---|
| **Java 21** | Language and runtime |
| **JavaFX 25** | Graphical user interface |
| **Maven** | Build tool, multi-module project |
| **JUnit 5** | Backend unit testing |
 
---
 
<p align="center"><i>Course project for PROG2 at Stockholm University.</i></p>
