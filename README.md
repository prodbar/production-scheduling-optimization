# Production Scheduling Optimization on Unrelated Parallel Machines

## Overview

This operations research project studies production scheduling on unrelated parallel machines under progressively more realistic constraints. It compares an Excel/OpenSolver exact base model, a Google OR-Tools CP-SAT model, a Genetic Algorithm and an Iterated Greedy metaheuristic.

## Dataset/Source

The base instance contains 50 jobs and 5 unrelated parallel machines, with processing times depending on the selected machine. The original Excel workbooks and generated CSV inputs are not included in this standalone repository because spreadsheets and CSV files are excluded from publication until explicitly approved.

## Methodology

- Base unrelated parallel machine scheduling problem with makespan minimization: `R || Cmax`.
- Extension 1: release dates.
- Extension 2: sequence-dependent setup times.
- Extension 3: precedence constraints.
- Extension 4: personnel/resource availability constraints.
- Extension 5: weighted tardiness objective.
- Comparison through Relative Percentage Deviation (RPD).

## Main Outputs

- Python scripts in `src/`.
- Final coursework report and execution instructions in `report/`.
- Computational summary files in `results/`.

## Tools

Python, Google OR-Tools, CP-SAT, Genetic Algorithm, Iterated Greedy, Excel/OpenSolver, NumPy and openpyxl.

## Repository Structure

```text
.
|-- data/
|   `-- README.md
|-- report/
|   |-- execution_instructions.pdf
|   `-- production_scheduling_optimization.pdf
|-- results/
|   |-- checkpoint.json
|   `-- computational_results.txt
|-- src/
|   |-- 01_generate_data.py
|   `-- 02_extensions.py
|-- .gitignore
|-- README.md
`-- requirements.txt
```

## Data Availability Note

Spreadsheets and generated CSV files are intentionally excluded. Recreate or place the required local files in `data/` according to the execution instructions.

## How to Run

```bash
pip install -r requirements.txt
python src/01_generate_data.py
python src/02_extensions.py
```

Before running, review path variables in the scripts and the execution instructions in `report/`.

