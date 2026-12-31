# Path Finding Visualizer

Watch the A* algorithm find the shortest path between two points, one step at a time.

![A* finding the shortest path around walls](docs/path-found.png)

## Features

- Draw your own map: place a start, an end and walls with the mouse
- See the search as it happens on a 50 × 50 grid
- Colours show what has been searched, what is next and the final path
- Clear the grid and try again without restarting

## Controls

| Input | Action |
|---|---|
| Left click | Place the start, then the end, then walls |
| Right click | Clear a square |
| Space | Start the search |
| C | Clear the whole grid |

## Design

A* always checks the most promising square next. It scores each square as:

**f(n) = g(n) + h(n)**

- **g(n):** steps taken from the start
- **h(n):** estimated steps left, using Manhattan distance (rows apart plus columns apart)

```mermaid
flowchart TD
    A[Add start to the queue] --> B[Take the square<br/>with the lowest f]
    B --> C{Is it the end?}
    C -->|Yes| D[Trace back and<br/>draw the path]
    C -->|No| E[Update its open neighbours<br/>and add them to the queue]
    E --> B
```

- `Spot` holds one square: its position, colour and neighbours.
- `algorithm()` runs the search with a priority queue.
- Movement is up, down, left and right. With Manhattan distance, the path found is always the shortest.

## Tech stack

Python, Pygame

## Run it

```bash
pip install pygame
python code.py
```
