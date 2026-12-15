# 2D Helmholtz FEM Solver

Learning project based on `FEM_Solvers.pdf`. We will build one C++ finite element solver and understand each part as we add it.

## Project target

- Solve the complex 2D Helmholtz equation on `[-1, 1] x [-1, 1]`.
- Run C1-C4: Gaussian source or left-incident plane wave, each with and without the circular dielectric inclusion.
- Follow the brief's constants, `e^(+i omega t)` convention, boundary signs, P2 triangular elements, frequencies, output grid, and validation criteria.

## Learning milestones

1. Choose and install one supported FEM library (MFEM or deal.II).
2. Build a tiny executable and make a mesh.
3. Assemble and solve C1, explaining each weak-form term as we implement it.
4. Validate the free-space case, then add the inclusion and plane-wave cases.
5. Interpolate, save, plot, and run the convergence checks.

## Current status

No solver code yet. The local compiler is Apple Clang; CMake and the FEM libraries were not found on the current command path. The library choice is our first setup decision.
