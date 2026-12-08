# UAV SNN Navigation

3D autonomous drone navigation through a procedurally generated city, built on
[PyBullet](https://pybullet.org/) with **RRT\* path planning** and a **neural
(spiking-inspired) waypoint controller**. The repository ships an expert
dataset of 90,000 RRT\* samples and a trained PyTorch model.

---

## Features

- **Urban simulation environment** (`envs/sim_env_city_v2.py`): buildings,
  trees, rooftop water tanks, cell towers, bridges and moving pedestrians on a
  ground plane. Five drones spawn at `x = -24` with random `y` goals at `x = +24`.
- **RRT\* planner** (`planners/rrt_star_3d.py`): 3D sampling-based planning with
  steer / nearest-neighbour / choose-parent / rewire steps.
- **Path smoothing** (`planners/path_smoother.py`): collision-aware shortcut
  smoothing.
- **Drone dynamics** (`physics/drone_dynamics.py`): velocity-based waypoint
  following.
- **Multi-UAV autopilot** (`envs/multi_uav_controller.py`): per-drone RRT\*
  paths, obstacle avoidance between drones, autopilot toggle.
- **Learned controller** (`main_simulation/train_snn.py`): PyTorch MLP/SNN that
  maps a local state vector to a normalized 2D steering command `(dx, dy)`.
- **Manual flight** (`main_simulation/manual_control.py`): fly a drone by
  keyboard with camera modes.
- **Experiment scripts** (root `*.py`): LightGBM / LSTM / Transformer
  baselines, stacking ensembles, NSE analysis, hybrid residual models.

## Project structure

```
.
├── envs/                     # PyBullet scenes + multi-UAV autopilot
│   ├── sim_env_city_v2.py    # main city environment used by everything below
│   ├── sim_env_city_v3.py    # later variants
│   ├── sim_env_city_v4.py
│   ├── multi_uav_controller.py
│   └── ...
├── planners/                 # RRT* planner + path smoothing
├── physics/                  # drone dynamics
├── controllers/              # snnTorch / MLP controllers (research)
├── models/
│   ├── snn_model.py          # LIF / surrogate-gradient building blocks
│   ├── building/             # building mesh + texture
│   └── drone/                # drone mesh + texture
├── main_simulation/
│   ├── generate_dataset.py   # collect RRT* expert samples -> dataset_rrt.csv
│   ├── train_snn.py          # train the waypoint network
│   ├── evaluate_model.py     # evaluate the trained model
│   ├── manual_control.py     # keyboard flight demo
│   ├── simulation_metrics.py # success rate / collision metrics
│   └── ...
├── dataset_rrt.csv           # 90,000 expert samples (16 MB)
├── best_model.pth            # trained model weights (state_dict)
├── timings_*.json            # collected runtime measurements
├── docs/                     # project report
│   └── UAV navigation Report.pdf
├── requirements.txt
└── LICENSE                   # MIT
```

## Requirements

- Python **3.10+**
- A display is required for GUI runs (PyBullet `GUI` mode). Use `gui=False`
  for headless dataset generation.

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS
pip install -r requirements.txt
```

> `pybullet` ships prebuilt wheels for Windows/macOS/Linux; no compiler is
> normally needed. On Linux, GUI mode may require `libgl1` and `libglib2.0-0`.

## Data and model

`dataset_rrt.csv` — one row per RRT\* expert step (90,000 rows):

| column | meaning |
| --- | --- |
| `px`, `py` | drone position (2D) |
| `gx`, `gy` | goal position |
| `dist` | Euclidean distance to goal |
| `obs_dist` | distance to the nearest obstacle surface |
| `obs_dx`, `obs_dy` | vector to that obstacle |
| `dx`, `dy` | expert steering command (target) |

`best_model.pth` is a `state_dict` that matches the `SNN` class defined in
`main_simulation/train_snn.py`.

## Running

Run commands **from the repository root** (the scripts resolve `dataset_rrt.csv`
relative to the working directory and import packages from the root).

```bash
# 1. Collect a fresh expert dataset (writes dataset_rrt.csv, headless)
python -m main_simulation.generate_dataset

# 2. Train the waypoint network (writes best_model.pth)
python -m main_simulation.train_snn

# 3. Evaluate
python -m main_simulation.evaluate_model

# 4. Fly manually (PyBullet GUI)
python -m main_simulation.manual_control

# 5. Run success / collision metrics
python -m main_simulation.simulation_metrics
```

Manual controls:

| key | action |
| --- | --- |
| `U` / `J` | forward / backward |
| `H` / `K` | strafe left / right |
| `+` / `-` (numpad) | up / down |
| `1` / `2` / `3` | third-person / top / follow camera |
| `P` | toggle autopilot |
| `Z` | show / hide RRT path |
| `Q` | quit |

### Research / experiment scripts

The root-level scripts (`1_lgb.py`, `2_mlp_lags.py`, `3_lstm_seq.py`,
`4_stack.py`, `advanced_pipeline.py`, `hybrid_*.py`, `analysis_nse.py`, ...)
explore LightGBM / LSTM / Transformer baselines and stacking on a separate
`expert_data_rrt_3d_v2_1000_noisy.npz` dataset. They are optional and need the
extra packages listed at the bottom of `requirements.txt`.

## Notes / known limitations

- The experiment scripts contain machine-specific absolute paths
  (`C:\Users\bhava\...`); edit `NPZ_PATH` before running them.
- `main_simulation/run_snn_control.py` expects a checkpoint named
  `snn_model.pth` (model + fitted scaler), which is not included. Use
  `best_model.pth` with `evaluate_model.py`, or retrain.
- `main_simulation/main_sim_basic.py` imports `sim_env` and `cloud_controller`,
  which are not part of this repository.
- `main_simulation/main_sim.py`, `main_simulation/manual_control_test.py` and
  `4_stack.py` are empty placeholders.
- `controllers/snn_controller_deep.py controllers.py` is an accidentally named
  duplicate kept for reference.

## License

MIT — see [LICENSE](LICENSE).
