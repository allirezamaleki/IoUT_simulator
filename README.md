# IoUT Simulator

IoUT Simulator is a Python-based underwater Internet of Things (IoT) network simulator. It models underwater nodes, packet transmission, energy consumption, delay, loss, and routing performance.

The project compares several shortest-path and routing methods, including delay-, loss-, energy-, hop-count-, and SDN-based approaches. It can generate node coordinates, run simulation scenarios, extract results, and produce result plots.

## Requirements

- Python 3
- `networkx`
- `matplotlib`

Install the Python dependencies with:

```bash
pip install networkx matplotlib
```

## Running the Simulator

From the repository root, run:

```bash
python Run.py
```

The main simulation parameters and routing methods are configured in `Run.py`. The simulator uses `coordinates.txt` for node positions and writes logs and numerical output to the repository directories.

## Output

- `Results.txt` and `Total_Results.txt` contain extracted simulation metrics.
- `ResultsText/` contains text results for each scenario.
- `ResultsFigs/` contains generated plots.
- `Throughput/` contains throughput traces for the simulated methods.

The core project code has been written by Dr. Reza Mohammadi for Bu-Ali Sina University.