# Assistant Personnel pour la Gestion du Temps

A Deep Q-Network (DQN) reinforcement-learning agent that learns to generate an optimized daily schedule, trained on real time-use habits of the American population.

The project uses the [American Time Use Survey (ATUS)](https://www.bls.gov/tus/) — over 3.3 million daily activity records — to learn realistic hourly activity preferences, then trains a DQN agent in a custom `gym` environment (`ScheduleEnv`) that picks the most relevant activity for each of the day's 24 hourly slots.

## Quick Links

- [Getting Started](Getting-Started) — installation and how to run the notebook pipeline
- [Methodology](Methodology) — data pipeline, environment design, and the DQN agent
- [FAQ](FAQ) — common questions about the dataset, environment, and agent
