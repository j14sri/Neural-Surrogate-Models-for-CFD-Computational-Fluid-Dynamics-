# Neural Surrogate Models for CFD (Computational Fluid Dynamics)

> Accelerate fluid flow simulations using deep learning.

## Overview

Traditional Computational Fluid Dynamics (CFD) simulations—while accurate—are computationally expensive and time-consuming, especially when used in real-time systems, optimization loops, or control. This project aims to **build a neural network-based surrogate model** that can **predict fluid flow fields** (e.g., pressure, velocity, vorticity) from geometry or simulation parameters **instantly**, acting as a drop-in replacement for CFD solvers.

**Core Idea**: Use supervised learning to approximate the output of CFD solvers like FEniCS or OpenFOAM, enabling near real-time fluid predictions with high spatial resolution.

---

## Project Goals

-  Simulate 2D incompressible flow over various geometries using FEniCS.
-  Extract velocity and pressure fields from simulations.
-  Train a CNN-based surrogate model to predict full flow fields.
-  Extend to 3D or time-dependent flow (future work).
-   Explore Geometry encodings: distance fields, parametric boundaries, etc.

---

## Tech Stack

-  **PyTorch** – deep learning framework
-  **FEniCS** – finite element solver for PDEs
-  **Matplotlib / Seaborn** – plotting
-  **NumPy / SciPy / Pandas** – preprocessing and data management
-  **OpenCV** – image preprocessing for geometry encoding

---


---

##  Problem Statement

> Given a 2D object boundary and boundary conditions, predict the pressure and velocity fields for steady-state incompressible Navier-Stokes flow.

---

##  Model Architecture

- **Input**: Grayscale image or encoded geometry grid (e.g., [128 x 128])
- **Output**: Multi-channel tensor for velocity components (u, v) and pressure
- **Architecture**: U-Net-style convolutional model with skip connections

---

##  Example Outputs

| Input Geometry | CFD Simulation | Model Prediction |
|----------------|----------------|------------------|
| Airfoil        | Pressure field |  Predicted pressure |
| Square block   | Velocity vector |  Predicted velocity |

---

##  Training Details

- Dataset: ~1000 flow simulations over varying shapes (airfoils, ellipses, rectangles)
- Loss: MSE (Mean Squared Error) between predicted and true flow fields
- Optimizer: Adam
- Hardware: Mac M2 CPU/GPU (Metal acceleration enabled)

---

##  Future Work

- Time-dependent flow prediction (unsteady simulations)
- Use of PINNs (Physics-Informed Neural Networks)
- 3D volumetric flow fields
- Reinforcement Learning for flow control

---

