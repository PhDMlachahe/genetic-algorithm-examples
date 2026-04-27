<div align="center">
<h1 align="center">Genetic Algorithm — Optimization Examples</h1>

  <p align="center">
    Step-by-step Genetic Algorithm implementations to minimize objective functions, from scalar to multivariate cases
  </p>

</div>

## Overview

A **Genetic Algorithm (GA)** is a metaheuristic optimization method inspired by biological evolution. Starting from a randomly generated population of candidate solutions, it iteratively applies three operators — **selection**, **crossover**, and **mutation** — to converge toward the optimum of an objective function.

This repository provides clean, well-documented notebook implementations of increasing complexity, each self-contained in its own folder with its results.

**Key design choices shared across all examples:**
- **Fixed population size**: after selection, crossover generates exactly the number of offspring needed to restore the population to its target size
- **Self-adaptive mutation**: the perturbation offset is the standard deviation of the current population, shrinking automatically as the population converges
- **Animated progress**: per-generation diagnostic plots are compiled into a GIF to visualize convergence

## Repository Structure

```
📦 genetic-algorithm-examples
 ┣ 📂 GA_1D_Point
 ┃ ┣ 📓 GeneticAlgorithm_Minimize_f_x_.ipynb
 ┃ ┗ 📂 results
 ┃   ┣ 🖼️ final_plot.png
 ┃   ┗ 🎞️ Genetic_Algorithm_Progress.gif
 ┣ 📂 GA_2D_Point
 ┃ ┣ 📓 GeneticAlgorithm_Minimize_f_x_y_.ipynb
 ┃ ┗ 📂 results
 ┃   ┣ 🖼️ final_plot.png
 ┃   ┗ 🎞️ Genetic_Algorithm_Progress.gif
 ┗ 📄 README.md
```

---

## Examples

### GA 1D Point — Minimization of f(x)

Minimizes a scalar function f(x) over a bounded interval [a, b]. Each individual in the population is a single float. This is the simplest case and serves as the foundational building block for higher-dimensional extensions.

**Default objective function:** `f(x) = x²` — global minimum at x = 0

**Notebook:** [`GA_1D_Point/GeneticAlgorithm_Minimize_f_x_.ipynb`](GA_1D_Point/GeneticAlgorithm_Minimize_f_x_.ipynb)

<p align="center">
  <img src="GA_1D_Point/results/final_plot.png" alt="GA 1D final plot" width="85%"/>
</p>
<p align="center"><i>Final generation diagnostic — objective function, best solution trajectory, std deviation, best cost, and per-generation timing</i></p>

---

### GA 2D Point — Minimization of f(x, y)

Extends the GA to a **2D search space**. Each individual is a point (x, y) ∈ [a, b] × [a, b]. The mutation offset is computed per dimension, and the diagnostic includes a 3D surface visualization of the objective function with the best solution highlighted.

**Default objective function:** `f(x, y) = x² + y²` — global minimum at (0, 0)

**Notebook:** [`GA_2D_Point/GeneticAlgorithm_Minimize_f_x_y_.ipynb`](GA_2D_Point/GeneticAlgorithm_Minimize_f_x_y_.ipynb)

<p align="center">
  <img src="GA_2D_Point/results/final_plot.png" alt="GA 2D final plot" width="85%"/>
</p>
<p align="center"><i>Final generation diagnostic — 3D surface with best point, x* and y* trajectories, std deviation, best cost, and per-generation timing</i></p>

---

## Hyperparameters

The table below summarizes the shared hyperparameters and their effect on the algorithm's behavior.

| Parameter | Description | Effect |
|---|---|---|
| `sizePopulation` | Total number of individuals (constant) | Larger → more diversity, slower per generation |
| `percentSelected` | Fraction of population kept after selection | Lower → stronger selective pressure |
| `probaCrossover` | Probability of crossover per pair | Higher → more offspring produced |
| `probaMutation` | Probability of mutation per individual | Higher → more exploration, slower convergence |
| `numberOfGeneration` | Number of iterations | More → finer refinement |
| `a, b` | Search domain bounds | Defines the feasible space |

---

## Contact

If you have any questions or would like to connect:

- 📬 Email me at [mlachahe.saidsalimo@gmail.com](mailto:mlachahe.saidsalimo@gmail.com)
- 🟦 Connect with me on [LinkedIn](https://www.linkedin.com/in/mlachahesaidsalimo/)
- ⬛ Read my thoughts on [Medium](https://medium.com/@mlachahesaidsalimo)
