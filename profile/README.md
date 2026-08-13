<div align="center">
  <img src=".assets/banner.png" alt="Elara: Efficient Lie-group Algorithms for Flexible Robotic Analysis and Control" style="width:100%;height:auto;max-width:100%;"/>
</div>

[![View Elara Toolbox on File Exchange](https://www.mathworks.com/matlabcentral/images/matlab-file-exchange.svg)](https://www.mathworks.com/matlabcentral/fileexchange/183990-elara-flexible-robot-simulation-and-control-toolbox) 
[![MATLAB](https://img.shields.io/badge/language-MATLAB-blue.svg)](https://www.mathworks.com/products/matlab.html)
![GitHub Repo stars](https://img.shields.io/github/stars/ELARA-Toolbox/ELARA?style=social)
![MATLAB Version](https://img.shields.io/badge/MATLAB-R2025b%2B-blue)
![Work in Progress](https://img.shields.io/badge/status-WIP-orange)

## Overview

ELARA, short for **Efficient Lie-group Algorithms for Flexible Robotic Analysis and Control**, is a MATLAB toolbox for the simulation and optimal control of robotic multibody systems consisting of rigid and highly flexible links.
It combines Lie-group kinematics on SE(3), rigid multibody dynamics, geometrically exact beam models, structure-preserving variational integration, and CasADi-based direct optimal control.

## Features

- Supports rigid-flexible multibody systems with open-tree kinematics consisting of rigid links, flexible beam links, and one-DoF revolute or finite-pitch screw joints
- Actuation via actuated screw joints or tendon actuation for continuum manipulators
- Analytic kinematics and differential kinematics on SE(3), including forward kinematics, geometric Jacobians, and derivatives of Jacobians
- Time integration using a highly efficient Lie-group variational integrator or any standard ODE solver through a general interface (including all MATLAB ODE solvers)
- CasADi-backed symbolic implementation for direct optimal control
- Direct optimal control with various time discretizations, including variational DMOC, Runge-Kutta (2nd and 4th order), and implicit-midpoint discretizations
- Extensive plotting, visualization, and animation functionality
- Optional MEX implementations of performance-critical simulation functions through MATLAB Coder

## Implementation

The current implementation is available in MATLAB (verified in R2025b) in the [ELARA repository](https://github.com/ELARA-Toolbox/ELARA).

> [!NOTE]  
> **Work in progress: We are planning some further improvements to increase accessibility. A full release is scheduled for September 2026.**

## Citation

If you use the Elara toolbox in your research, please cite:

**BibTeX:**

```bibtex
@article{HK24,
  title = {Relative-Kinematic Formulation of Geometrically Exact Beam Dynamics Based on {{Lie}} Group Variational Integrators},
  author = {Herrmann, Maximilian and Kotyczka, Paul},
  year = 2024,
  month = dec,
  journal = {Computer Methods in Applied Mechanics and Engineering},
  volume = {432},
  pages = {117367},
  issn = {00457825},
  doi = {10.1016/j.cma.2024.117367},
}
@inproceedings{HPK26,
  title = {Discrete {{Geometric Modeling}} and {{Extended State Estimation}} of {{Continuum Robots}}},
  booktitle = {IFAC World Congress},
  author = {Herrmann, Maximilian and Pfeiffer, Leander and Kotyczka, Paul},
  year = 2026,
  address = {Busan},
  }
```

**APA:**

> Herrmann, M., & Kotyczka, P. (2024). Relative-kinematic formulation of geometrically exact beam dynamics based on Lie group variational integrators. Computer Methods in Applied Mechanics and Engineering, 432, 117367. https://doi.org/10.1016/j.cma.2024.117367

> Herrmann, M., Pfeiffer, L., & Kotyczka, P. (2026). Discrete Geometric Modeling and Extended State Estimation of Continuum Robots. IFAC World Congress.


## Authors

- Maximilian Herrmann [TUM, Chair of Automatic Control]
- Leander Pfeiffer [TUM, Chair of Automatic Control]

## Contact & Support

For questions, issues, or feature requests:

- Open an issue on GitHub
- Contact [Maximilian Herrmann](mailto:maximilian.herrmann@tum.de) or [Leander Pfeiffer](mailto:leander.pfeiffer@tum.de)
