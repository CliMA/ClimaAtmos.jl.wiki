# Current interface ideas

## User stories
Climate model users usually want to either test scientific hypotheses related to adjusting forcing terms or boundary conditions (e.g., they want to take an almost complete model and tweak parameters or a select few component), or they want to add a modified model component and analyze its properties (e.g., testing out a different convection scheme).

## Requirements
- User-friendly -> hierarchy of structures that allow progressively more defaults
- Allows for REPL-driven development -> plotting and inspection
=> small, functional, and modular components
- Allows for different parallel models (rapid-prototyping in parallel for different science goals)
=> ideally several models can be worked on in parallel (avoiding PR queues)
- Allows for complex time-stepping schemes to be used (splitting of tendencies)
=> Default splitting of a model should yield explicit right-hand side, more sophisticated splitting types can be applied to generate sets of right-hand side functions.
- Design should allow for bulk of model development by scientists to occur in building right-hand sides and their components (this includes parameterizations).
- Allow for centralized parameter sets to connect with DA/ML work.

## Current top-level design components
- ParameterSet

Contains all parameters of the model and domain specification. Needs to give access to parameters and support distributional information.

- DiscretizedDomain

Contains the abstract domain information and parameters that specify the discretization.

- EquationSet

Contains information about the equations we want to solve (physics components, etc.).

- BoundaryConditions

Boundary conditions for all variables.

- InitialCondititons

Initial conditions for all variables.

- Model

Serves as a container and helps with defaults (e.g., IdealizedDryAtmosModel).

- SplittingStyle

Serves to define the kind of splitting applied to a model (e.g., Implicit-Explicit for sound, etc.).

- TimeStepper

Contains ODE solver specification.

- Callbacks

Monitoring and diagnostics tools.

- Simulation

Controls the assembly of the model and timesteppers.

# Contribution goals
Ultimately the code needs to get out of the way of the scientists and integrate well with existing science workflows. This means that layers around the core equations need to be lightweight to allow for the debugging of physics and parameterization bugs. We want scientists from many areas to be able to contribute to the codebase. A measure of success could be PRs lead by scientists or code adoption.

# Compare design ideas to our current interfaces

## Aleph.jl

1. `ModelSetup`
  - `equations`: an `AbstractEquationSet`, e.g. `ThreeDimensionalEuler`
  - `boundary_conditions` a tuple of conditions
  - `initial_conditions`: a tuple of functions which set each component
  - `parameters`: a named tuple of parameter values  
2. `Simulation`
  - `backend`: what engine to use
  - `discretized_domain`
  - `model` the `ModelSetup` object
  - `splitting` default to `NoSplitting`
  - `timestepper`
  - `callbacks`

## Oceananigans.jl

1. an `AbstractModel`, e.g. `IncompressibleModel`
  - `architecture`
  - `grid` (equivalent to `discretized_domain`)
  - `advection`: stencil
  - `timestepper`
  - `tracers`
  - `buoyancy` and other model-specific terms
  - ...
  - `boundary_conditions`: a named tuple setting the boundary conditions for each variable.

2. `set!(model, ...)` to set the initial conditions

3. `TimeStepWizard` for CFL conditions

4. `Simulation`
  - `model`
  - `stop_time`
  - `Δt = wizard`
  - callbacks for printing progress, saving output etc