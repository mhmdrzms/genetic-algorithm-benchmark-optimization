# Genetic Algorithm Benchmark Optimization

## Overview

This project implements and evaluates a Genetic Algorithm (GA) on a collection of benchmark optimization functions.

The experiments investigate how the Genetic Algorithm performs across different optimization landscapes and problem dimensions.

## Benchmark Functions

The project evaluates nine benchmark functions:

- Sphere
- Step
- Zakharov
- Griewangk
- Rastrigin
- Rosenbrock
- Ackley
- Schwefel
- Easom

## Experimental Setup

The algorithm is evaluated across three problem dimensions:

- 10 dimensions
- 30 dimensions
- 50 dimensions

The Genetic Algorithm uses the following configuration:

| Parameter | Value |
|---|---:|
| Population Size | 30 |
| Number of Generations | 100 |
| Crossover Rate | 0.9 |
| Mutation Rate | 0.2 |
| Selection Method | Roulette Wheel |
| Crossover Method | Arithmetic Crossover |
| Mutation Method | Gaussian Mutation |
| Elitism | Enabled |

## Genetic Algorithm Components

The implementation includes:

- Population initialization
- Fitness evaluation
- Roulette Wheel Selection
- Arithmetic Crossover
- Gaussian Mutation
- Elitism
- Evolution over multiple generations

## Objectives

The main goals of this project are:

- Evaluate Genetic Algorithm performance on different benchmark functions.
- Study the effect of increasing problem dimensionality.
- Compare optimization behavior across different objective landscapes.
- Investigate the algorithm's ability to approach optimal solutions.

## Technologies

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the notebook using Jupyter Notebook or Google Colab.
4. Run the cells sequentially.

## Project Type

Educational project in Evolutionary Computation and Optimization.

