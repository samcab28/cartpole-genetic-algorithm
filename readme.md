# Genetic Algorithm for CartPole Control

Evolutionary optimization of linear control policies for the CartPole-v1 balancing problem. Evaluates 27 experimental configurations across population sizes, generation counts, and crossover operators to identify convergence patterns and parameter sensitivity.

---

## Table of Contents

- [Overview](#overview)
- [Problem Formulation](#problem-formulation)
- [Algorithm Design](#algorithm-design)
- [Experimental Matrix](#experimental-matrix)
- [Results](#results)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Key Takeaways](#key-takeaways)
- [Authors](#authors)
- [License](#license)

---

## Overview

CartPole is a classic control benchmark: balance an inverted pendulum on a moving cart by applying discrete left/right forces. Rather than using gradient-based reinforcement learning, this project evolves control policies through a genetic algorithm (GA) that operates on a 4-gene chromosome representing weights for each state variable.

The approach is deliberately minimal -- a linear policy `action = sign(w . s)` with only 4 parameters -- to isolate the behavior of the evolutionary operators from model complexity. Despite this simplicity, multiple configurations reliably converge to the maximum fitness of 500 steps.

---

## Problem Formulation

**Environment:** Gymnasium `CartPole-v1`

**State space (4 continuous variables):**

| Variable | Symbol | Range |
|---|---|---|
| Cart position | x | [-4.8, 4.8] |
| Cart velocity | x_dot | (-inf, inf) |
| Pole angle | theta | [-24 deg, 24 deg] |
| Pole angular velocity | theta_dot | (-inf, inf) |

**Action space:** Binary -- push left (0) or push right (1).

**Termination:** Episode ends when the pole angle exceeds +/-12 deg, the cart leaves +/-2.4 units, or 500 steps are reached (success).

**Control policy:**

```
action = 0  if  w . s < 0
action = 1  if  w . s >= 0
```

where `w = [w1, w2, w3, w4]` is the chromosome and `s` is the observed state vector.

**Fitness function:**

```
fitness(w) = (1/N) * sum(R_i(w))  for i = 1..N
```

where N = 3 episodes per evaluation and R_i is the total reward (steps survived, max 500).

---

## Algorithm Design

### Chromosome

A 4-dimensional real-valued vector initialized uniformly in [-1, 1] and clamped to [-2, 2] throughout evolution.

### Selection

Elitist selection retaining the top 20% of the population. Remaining slots are filled by offspring of selected parents.

### Crossover Operators

| Method | Mechanism |
|---|---|
| Uniform | Each gene independently chosen from parent 1 or parent 2 with p=0.5 |
| Single-point | Random cut point k; child = parent1[0:k] + parent2[k:4] |
| Two-point | Two cut points k1 < k2; middle segment swapped between parents |

### Mutation

Gaussian perturbation applied with 10% probability per individual:

```
w' = w + N(0, 0.2^2)
```

Result clamped to [-2, 2].

### Parallelization

Fitness evaluation is parallelized across `n-1` CPU cores (where n is the available core count), as episode simulations are independent and represent the computational bottleneck.

---

## Experimental Matrix

3 population sizes x 3 generation counts x 3 crossover methods = **27 configurations**

| Parameter | Values |
|---|---|
| Population size | 10, 20, 30 |
| Generations | 10, 30, 50 |
| Crossover | Uniform, Single-point, Two-point |

Each configuration produces convergence plots (average and max fitness per generation) and persists the best individual as JSON.

---

## Results

Multiple configurations achieved the maximum fitness of 500 steps. Key observations from the 27-configuration sweep:

**Convergence reliability increases with generations and population size.** Configurations with 50 generations and 30 individuals showed the most consistent convergence across crossover methods. Smaller configurations (10 gen / 10 pop) occasionally found optimal solutions but with higher variance across runs.

**Crossover method affects convergence speed, not ceiling.** All three methods reached maximum fitness given sufficient generations. Uniform crossover maintained higher genetic diversity, while single-point and two-point crossover preserved building blocks more effectively, leading to faster early convergence in some configurations.

**Diminishing returns beyond moderate configurations.** Populations of 20-30 individuals with 30-50 generations were sufficient. Larger configurations increased compute time without meaningful improvement in final fitness.

**Policy quality varies despite equal fitness.** Agents scoring 500 steps differed in control smoothness -- some maintained balance with minimal corrections while others exhibited oscillatory behavior. The fitness function alone does not capture this qualitative difference.

### Sample Convergence Plots

The `results/` directory contains convergence plots for all 27 configurations, comparing the three crossover methods side by side for each population/generation combination.

---

## Project Structure

```
.
├── README.md
├── src/
│   ├── genetic_algorithm.py       # Core GA: selection, crossover, mutation
│   ├── cartpole_agent.py          # Chromosome-to-policy mapping and fitness eval
│   ├── experiment_runner.py       # 27-config sweep with parallelization
│   └── visualization.py           # Convergence plot generation
├── results/
│   ├── plots/                     # Convergence plots per configuration
│   └── best_individuals/          # JSON-serialized best chromosomes
├── docs/
│   └── informe.tex                # Full LaTeX report
└── requirements.txt
```

---

## How to Run

### Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Python | >= 3.9 | Runtime |
| pip | any | Package management |

### Setup

```bash
git clone https://github.com/<your-username>/cartpole-genetic-algorithm.git
cd cartpole-genetic-algorithm

pip install -r requirements.txt
```

**Core dependencies:** `gymnasium`, `numpy`, `matplotlib`, `multiprocessing` (stdlib).

### Run the Full Experiment

```bash
python src/experiment_runner.py
```

This executes all 27 configurations, generates convergence plots in `results/plots/`, and saves best individuals to `results/best_individuals/`.

### Visualize a Trained Agent

```bash
python src/cartpole_agent.py --weights results/best_individuals/pop30_gen50_uniform.json --render
```

---

## Key Takeaways

**Genetic algorithms are a viable alternative to RL for low-dimensional control.** With only 4 parameters to optimize, the GA converges reliably and requires no gradient computation, replay buffers, or reward shaping.

**The sweet spot is modest.** 20-30 individuals over 30-50 generations is sufficient for CartPole. Over-provisioning compute does not proportionally improve outcomes.

**Fitness functions should capture policy quality, not just survival.** Two agents that both score 500 can exhibit very different control behavior. Future work should incorporate energy efficiency or smoothness penalties.

**Parallelization matters.** Episode simulation is embarrassingly parallel. Distributing fitness evaluation across cores makes exhaustive parameter sweeps practical on commodity hardware.

---

## Authors

- **Samir Fernando Cabrera Tabash**
- **Pablo Mauricio Mesen Alvarado**
- **Luis Gerardo Urbina Salazar**

Built for the IC-6200 Artificial Intelligence course at Instituto Tecnologico de Costa Rica (TEC), Cartago campus.

---

## License

Academic project.