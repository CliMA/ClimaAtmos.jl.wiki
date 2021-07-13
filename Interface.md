# Current interface first-pass ideas
## Requirements
- User-friendly -> hierarchy of structures that allow progressively more defaults
- Allows for REPL-driven development -> plotting and inspection
=> small, functional, and modular components
- Allows for different parallel models (rapid-prototyping in parallel for different science goals)
=> ideally several models can be worked on in parallel (avoiding PR queues)
- Allows for complex time-stepping schemes to be used (splitting of tendencies)
=> Default splitting of a model should yield explicit right-hand side, more sophisticated splitting types can be applied to generate sets of right-hand side functions.
- Design should allow for bulk of model development by scientists to occur in building right-hand sides.

## Current top-level concepts needed
- ParameterSet
- DiscretizedDomain
- EquationSet
- BoundaryConditions
- InitialCondititons
- Model
- SplittingStyle
- TimeStepper
- Callbacks
- Simulation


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