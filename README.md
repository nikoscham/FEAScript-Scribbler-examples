<img src="https://feascript.github.io/FEAScript-website/assets/feascript-scribbler.png" width="80" alt="FEAScript Scribbler examples logo">

# FEAScript-Scribbler-examples

This repository showcases a collection of finite-element analysis (FEA) examples built with [FEAScript](https://feascript.com/) and designed to run on [Scribbler](https://scribbler.live/), an interactive JavaScript notebook environment with pre-loaded scientific libraries.

You can also explore and run these examples live on [Scribbler Hub](https://hub.scribbler.live/portfolio/#!nikoscham/FEAScript-Scribbler-examples).

## Examples

### Creeping flow (creepingFlow)

- **Creeping flow in a 2D lid-driven cavity**: 2D steady Stokes (incompressible creeping flow) simulation in a rectangular cavity with no-slip walls and a moving top lid, solved with Taylor-Hood mixed finite elements (Q2/Q1).
- **Creeping flow in a 2D lid-driven cavity, on a generated triangle mesh**: the same cavity on quadratic triangles that FEAScript generates itself, with Taylor-Hood mixed finite elements (P2/P1).
- **Creeping flow through a 2D pillar array**: 2D steady Stokes flow in a channel with a staggered array of round pillars, on an unstructured Gmsh mesh of quadratic triangles with Taylor-Hood mixed finite elements (P2/P1).

### Euler-Bernoulli beam (eulerBernoulliBeam)

- **Cantilever beam under a tip load**: 1D Euler-Bernoulli cantilever beam bending under a concentrated tip load, solved with cubic Hermite elements and verified against the analytical solution.

### Front propagation (frontPropagation)

- **Solidification front propagation in a 2D domain**: 2D steady-state eikonal equation problem modeling the movement of a solidification interface (e.g., in metal cooling or crystal growth), with constant-value boundary conditions on three sides and zero-gradient on the remaining boundary.

### General-form PDE (generalFormPDE)

- **Advection-diffusion with a Gaussian source term**: 1D advection-diffusion problem with a source term, demonstrating the use of constant value and zero-gradient boundary conditions.

### Heat conduction (heatConduction)

- **Heat conduction through a wall**: 1D heat transfer with convection and constant temperature boundary conditions.
- **Heat conduction in a 2D fin**: 2D heat transfer in a cooling fin with symmetry, convection, and constant-temperature boundaries.
- **Heat conduction in a 2D fin, on a Gmsh mesh**: the same fin on a mesh of quadratic quadrilaterals imported from Gmsh, with the boundaries named by the Gmsh physical groups.
- **Heat conduction in a 2D fin, on a generated triangle mesh**: the same fin on quadratic triangles that FEAScript generates itself.
- **Heat conduction in a 2D fin with a hole, on a Gmsh mesh**: the fin with a circular hole that loses heat by convection, on a Gmsh mesh.
- **Heat conduction in a 2D rhomboid fin, on a Gmsh mesh**: a fin with a slanted shape, on a Gmsh mesh of quadratic quadrilaterals.

Read the full Scribbler blog post regarding the heat transfer examples: [Heat Transfer Finite Element Simulations in JavaScript using FEAScript](https://scribbler.live/2025/08/25/Heat-Transfer-Finite-Element-Simulations-in-JavaScript-using-FEAScript.html).

## License

The examples in this repository are released under the [MIT license](LICENSE), the same license as the [FEAScript core library](https://github.com/FEAScript/FEAScript-core).
