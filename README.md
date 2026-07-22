# Correlations-between-two-vortices-in-dry-active-matter
Data availability for the paper on Correlations between two vortices in dry active matter.


# Data and Source Code Availability

This repository contains the source code and input files used to perform the numerical simulations presented in:

**"Correlations between two vortices in dry active matter"**

The simulations are based on the two-dimensional Angular Brownian Model (ABM) described in the paper. The system consists of active particles interacting with two identical circular obstacles under periodic boundary conditions.

## Repository contents(please do not change the another input files to avoid problems)

* `2N_OBS2_otiEuler.c` — C source code implementing the numerical simulations.
* `b1.in` — Input file containing the simulation parameters.
* `filegap.txt` — File containing the gap parameter used in the simulation.
* 'file_diamobs1.txt'-- File containing the size of the obstacles
* 'fileDen.txt'_ File containing the density of particles in free space

## Compilation

The source code can be compiled using the GNU C Compiler (`gcc`):

```bash
gcc 2N_OBS2_otiEuler.c -lm -o b1
```

This command generates an executable file named `b1`.

## Running the simulation

After compilation, the simulation can be executed using:

```bash
./b1
```

The simulation reads the parameters specified in the input file `b1.in`. The input file includes parameters such as the number of independent realizations, particle diameter, angular noise intensity, number of obstacles, simulation time, integration time step, particle interaction stiffness, obstacle interaction stiffness, and self-propulsion velocity.

The parameter values used in the input file correspond to the numerical model described in the paper.

## Reproducibility

The source code and input files provided in this repository allow the numerical simulations presented in the paper to be reproduced. The results depend on the simulation parameters, initial conditions, and random-number generation used by the code.

For details about the model, simulation protocol, parameter ranges, and observables, please refer to the main article.

## Software requirements

The simulations require:

* A C compiler, such as `gcc`;
* The standard C library;
* The mathematical library (`libm`).

No external software packages are required to compile and run the simulation.

## Citation

If you use this source code, please cite the associated publication:

> F. P. S. Júnior, J. L. C. Domingos, F. Q. Potiguar, and W. P. Ferreira, "Correlations between two vortices in dry active matter," *Physica A: Statistical Mechanics and its Applications* **656**, 130181 (2024).

DOI: 10.1016/j.physa.2024.130181

