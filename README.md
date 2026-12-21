# Smart Traffic Management System using AI

An adaptive traffic signal controller that reduces vehicle waiting time at a
four-way junction by reacting to real traffic conditions instead of running on
a fixed timer.

Capstone Project, B.Tech CSE (AI & DS), GITAM School of Technology, Bengaluru.

## Results

Measured against a fixed-time baseline in Eclipse SUMO. Identical demand,
identical random seed, one hour of simulated traffic per run.

| Demand | Baseline wait | Adaptive wait | Improvement |
|---|---|---|---|
| Low (350 veh/h) | 9.43 s | **5.66 s** | 40.0% |
| Medium (550 veh/h) | 11.40 s | **7.21 s** | 36.7% |
| High (680 veh/h) | 22.42 s | **11.88 s** | 47.0% |

All runs pass signal-safety validation with zero timing violations.

## How it works

Four cameras, one per approach, detect and classify vehicles into five classes
(car, motorcycle, auto-rickshaw, bus/truck, emergency). Per-approach queue
lengths and vehicle counts feed a signal controller, which decides each second
whether to hold or end the current green. Every run is stored and compared
against the fixed-time baseline on a dashboard.

![System Architecture](docs/diagrams/png/01_System_Architecture.png)

## The controller

A vehicle-actuated design using gap-out logic, the same principle real
actuated signals use:

- Hold the green while vehicles remain queued on the served approaches
- End it when the queue clears, or at the maximum green time
- Switch early if the waiting direction's queue grows too long
- Pre-empt immediately for emergency vehicles

Minimum and maximum green times are enforced in code, so no controller can
produce an unsafe signal plan. Any run that violates them is marked invalid.

## Tech stack

| Layer | Tools |
|---|---|
| Simulation | Eclipse SUMO, TraCI |
| Vision | YOLOv8, OpenCV |
| Backend | FastAPI, SQLite |
| Frontend | React, Vite, Recharts |

## Running it

Requires [Eclipse SUMO](https://eclipse.dev/sumo/) with `SUMO_HOME` set.

```bash
pip install -r requirements.txt

# build the junction and record the baseline
python -m src.simulation.build_network
python -m src.simulation.run_sumo --controller fixed_time --demand medium

# run the adaptive controller
python -m src.simulation.run_sumo --controller rule_based --demand medium

# load results and start the API
python -m src.backend.ingest
python -m uvicorn src.backend.main:app --reload

# dashboard
cd frontend && npm install && npm run dev
```

API docs at http://127.0.0.1:8000/docs, dashboard at http://localhost:5173.

## Project structure

```
src/
  contracts/    shared data types - every module talks through these
  simulation/   SUMO network, signal controllers, experiment runner
  vision/       vehicle detection and classification
  backend/      FastAPI service and storage
  tools/        synthetic metrics generator for testing
frontend/       React dashboard
runs/           recorded experiment results
docs/diagrams/  architecture, data flow, workflows
```

All modules communicate through the dataclasses in `src/contracts/schema.py`.
Nothing imports another module's internals, so each part can be built and
tested independently.

## Team

| Member | Responsibility |
|---|---|
| Guturi Venkata Ranga Shanmukha Sai | Team lead, backend, database, prediction |
| Poreddy Narendra Reddy | SUMO simulation, signal control |
| Sree Sai Surya Vinay Sunkara | Computer vision, vehicle analytics |
| Chippala Yaswanth | Frontend, testing, deployment |

Guide: Dr. Shyamala Boosi, Assistant Professor.

## Status

- [x] SUMO junction and fixed-time baseline
- [x] Rule-based adaptive controller
- [x] Backend API and database
- [x] Dashboard
- [ ] Vehicle detector training
- [ ] Fuzzy logic controller
- [ ] End-to-end integration
