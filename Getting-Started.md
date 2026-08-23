# Getting Started

## Installation

```bash
pip install -r requirements.txt
```

Key dependencies: pandas, NumPy, TensorFlow/Keras, OpenAI Gym, Matplotlib, Seaborn.

## Running the pipeline

The notebooks are meant to run in order and expect the ATUS dataset (not included in this repo due to its size) at `../Data/raw/atus_full_selected.csv`:

```bash
jupyter notebook notebooks/
```

1. `1_data_exploration.ipynb` — explore the raw ATUS data.
2. `2_data_preprocessing.ipynb` — clean and encode it into a model-ready set.
3. `environment_setup.py` — defines the custom `ScheduleEnv` gym environment (imported by the later notebooks, not run standalone).
4. `4_dqn_implementation.ipynb` — defines the DQN agent.
5. `5_model_training.ipynb` — trains the agent on `ScheduleEnv`.
6. `6_evaluation.ipynb` — evaluates and visualizes the generated schedules.

`dashboard/app.py` is a placeholder for a future schedule-visualization interface — it's currently empty and not yet implemented.

## How CI validates the project

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) validates the structural integrity of all notebooks and checks the syntax of `environment_setup.py` on every push. Full training requires the ATUS dataset (not provided in the repo), so it is not executed in CI.
