# Electrical-Simulator

![Building a voltage divider, running the simulation and hovering wires to read node voltages](docs/demo.gif)

A browser-based circuit simulator. You drag resistors, sources, capacitors, inductors and a
voltage-controlled current source onto a grid, wire them together, and press play. The circuit
is sent over a WebSocket to a C++20 engine. The engine models the circuit as a graph: each
node keeps an adjacency list of the components it connects to, and a disjoint-set (union-find)
structure merges wired-together terminals into electrical nodes. It then solves for node
voltages with modified nodal analysis. The frontend is plain JavaScript, HTML and CSS with no
framework. You read the results by hovering over a wire to see its node's voltage.

## How it works

1. **Frontend (`public/`).** Every component is a DOM element on a 20 px grid. When you press
   play, the wire manager groups touching wire segments into nets and uses a DFS to find
   which component terminals each net joins. The client then sends the circuit as short
   text messages (`add component:Resistor/100`, `CONNECT:N1,N3`, `GROUND:N2`, `SIMULATE:`).
2. **Transport.** The backend is built on
   [WsDispatcher](https://github.com/lazarr1/ws-dispatcher), a multithreaded WebSocket server
   on Boost.Asio/Beast. Each connection gets its own session and its own circuit. Messages
   are handled on a worker thread pool.
3. **Graph building (`src/circuit.cpp`).** Each new component gets its own terminal nodes.
   `CONNECT` messages merge them with union-by-size. Each set's root keeps the list of its
   children and the components the node touches, with the current direction into each one.
4. **Solving (`src/circuit_solver.cpp`).** Each component stamps its contribution into an
   MNA matrix. Voltage sources add an extra row for their branch current. Capacitors and
   inductors use time-stepped companion models: an equivalent resistor plus a current
   source. The system is solved with LU factorisation (Boost uBLAS) at each 10 ms step.
   The final node voltages go back to the browser as JSON.

## Build and run

### Prerequisites

- CMake 3.10 or newer
- A C++20 compiler
- Boost 1.80 or newer, including `program_options`
- Git and an internet connection on the first configure: CMake downloads `nlohmann/json` and `WsDispatcher`
- Python 3, or any other static file server, to serve the frontend

On macOS with Homebrew:

```bash
brew install cmake boost
```

On Ubuntu/Debian:

```bash
sudo apt install build-essential cmake git libboost-all-dev
```

### Build the backend

```bash
cmake -S . -B build -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build
```

The `CMAKE_POLICY_VERSION_MINIMUM` flag is needed with CMake 4.x, because the bundled
nlohmann/json release declares an older minimum version. CMake 3.x ignores it.

The executable is written to `build/build/websocket`. To copy it to `bin/websocket`, run:

```bash
cmake --install build
```

### Run

Start the backend. It listens for WebSockets on port 8080:

```bash
./build/build/websocket
```

In a second terminal, serve the frontend:

```bash
cd public && python3 -m http.server 8000
```

Open <http://localhost:8000>. When the page is served from `localhost` or `127.0.0.1`, the
client connects to `ws://localhost:8080`.

### Docker

```bash
docker compose up --build
```

This starts the backend on port 8080 and an nginx frontend on <http://localhost:90>.

## Using the simulator

- Click a component in the toolbox, move the mouse to where you want it, and click to place it.
- Drag a placed component to move it. Hover over it and press **R** to rotate it, or **Backspace** to delete it.
- Double-click a component to change its value (resistance, voltage, and so on).
- Press the mouse on a terminal (the black dots) and drag to draw a wire.
- Add a ground, then press play. Hover over any wire to see its node voltage.
