# Numerical Methods and Interpolation

A collection of Python implementations for numerical methods commonly used in root finding, finite-difference calculations, interpolation, and linear-system solving.

## Algorithms

| Topic | Implementation |
|---|---|
| Newton–Raphson method | [Newton_Raphson.py](./Newton_Raphson.py) |
| Backward difference | [backward_difference.py](./backward_difference.py) |
| Backward difference interpolation | [backward_difference_interpolation.py](./backward_difference_interpolation.py) |
| Bisection method | [bisection.py](./bisection.py) |
| Divided differences | [divided_difference.py](./divided_difference.py) |
| Forward difference | [forward_difference.py](./forward_difference.py) |
| Forward difference interpolation | [forward_difference_interpolation.py](./forward_difference_interpolation.py) |
| Gaussian elimination | [gauss.py](./gauss.py) |
| Gauss–Jordan elimination | [gauss_jordan.py](./gauss_jordan.py) |
| Lagrange interpolation | [lagrangee's_interpolation.py](./lagrangee's_interpolation.py) |
| Regula Falsi method | [regula_false.py](./regula_false.py) |
| Secant method | [secent.py](./secent.py) |

## Requirements

- Python 3
- No third-party dependencies are required by the current scripts.

## Run an implementation

1. Clone the repository:

   ```bash
   git clone https://github.com/LousyCake/CONM.git
   cd CONM
   ```

2. Run an individual script:

   ```bash
   python bisection.py
   ```

   Replace `bisection.py` with the implementation you want to execute.

Each file is a standalone implementation. Review its source to understand the expected input values and execution flow before running it.

## Scope and limitations

This repository is intended for learning and experimentation. Numerical stability, convergence conditions, input validation, and edge cases vary by algorithm and should be reviewed before using any implementation in a scientific or production workflow.

## License

No license file is currently included in this repository. Unless a license is added, reuse and redistribution are not explicitly granted.
