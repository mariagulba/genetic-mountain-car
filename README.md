# Genetic Algorithm for MountainCar-v0

This project presents the adaptation of a genetic algorithm to the `MountainCar-v0` environment from the Gymnasium library.

The goal of the environment is to control a car located between two hills and make it reach the top of the right hill. The observation space consists of two continuous values: the car's position and velocity. The action space contains three discrete actions: accelerate left, do nothing, and accelerate right.

## Project description

In this project, each individual represents a control policy for the agent. The continuous observation space is discretized into a finite number of states. Each gene in the genotype defines the action that should be performed in a specific discretized state.

The genetic algorithm uses:

- roulette wheel selection,
- one-point crossover,
- mutation,
- elitism,
- fitness evaluation based on the average reward and the best reached position.

## Results

The best individual was able to reach a position above the target value of `0.5`, which means that the agent successfully solved the MountainCar-v0 environment.

## Technologies

- Python
- NumPy
- Matplotlib
- Gymnasium
- Jupyter Notebook

## How to run

Install the required dependencies:

```bash
pip install -r requirements.txt