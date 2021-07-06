# Aleph.jl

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


# Oceananigans.jl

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