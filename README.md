# 3D SSFM Solver for Driven GPE (Floquet Dynamics)

> 🚧 **Master's Thesis Project (Early-Stage Numerics)** 🚧
> *This repository holds the numerical companion to my M.S. thesis on periodically driven Bose gases. The thesis is currently analytical-first; the codebase is a work in progress and is expanded as the analytics mature.*

## Overview
This repository implements a basic 3D solver for the time-dependent Gross-Pitaevskii equation (GPE), used to probe the non-equilibrium dynamics of a weakly-interacting Bose gas under a time-periodic square-wave drive. It serves as a testbed for ideas developed in the analytical framework (moving-frame Hamiltonian, candidate Emergent Conserved Operators).

The solver uses the **Split-Step Fourier Method (SSFM)**: the potential and non-linear interaction terms are applied in real space, and the kinetic term in momentum space via 3D FFTs.

## Theoretical Framework

With $\hbar=1$, the mean-field dynamics are governed by the GPE in three dimensions:

$$i\frac{\partial \Psi(\mathbf{r},t)}{\partial t} = \left[ -\frac{\nabla^2}{2m} + V(\mathbf{r})\,\Gamma_D\,\text{Sgn}[\sin(\Omega t)] - \mu + g\,\vert\Psi(\mathbf{r},t)\vert^2 \right] \Psi(\mathbf{r},t)$$

Where:
*   $\Gamma_D$: Drive strength
*   $\Omega = 2\pi/T$: Drive frequency
*   $\mu$: Chemical potential
*   $V(\mathbf{r})$: Spatial potential coupled to the drive
*   $g = 4\pi a_s/m$: Contact interaction strength, fixed by the $s$-wave scattering length $a_s$

## Computational Methodology

### 1. Imaginary Time Evolution (Ground State Preparation)
Before applying the drive, the ground state is found by evolving the GPE in imaginary time ($\tau = it$). The SSFM operator damps out excited states until $\mu$ converges within a specified tolerance.

### 2. Real-Time SSFM Propagation
The non-commuting kinetic ($\hat{T}$) and potential/interaction ($\hat{V}$) operators are factorized using Strang splitting. For each time step, the solver:
1. Applies half a step of the real-space potential and non-linear interaction.
2. Transforms the wavefunction to 3D momentum space via FFT.
3. Applies a full step of the kinetic operator using the exact $K^2$ dispersion relation.
4. Transforms back to real space via IFFT.
5. Applies the remaining half step of the potential.

### 3. Observables Tracking
During real-time propagation, the solver records period-averaged observables via trapezoidal integration:
*   $\langle H_V \rangle$: expectation of the drive-coupled spatial potential, this is our prospective ECO.
  
## Status
- [x] 3D Cartesian grid generation and $K$-space mapping
- [x] Imaginary-time evolution for ground state preparation
- [x] Real-time 3D SSFM propagation
- [x] Square-wave drive operator
- [x] Basic observable tracking and period-averaging
- [ ] Non-isotropic spatial potential $V(\mathbf{r})$
- [ ] Bogoliubov-de Gennes (BdG) fluctuations on top of the GPE background
- [ ] Quantum-depletion diagnostic

## Dependencies
*   `numpy` (core matrix operations and FFT)
*   `scipy` (numerical integration via `scipy.integrate.trapezoid`)
*   `matplotlib` (observable visualization)
