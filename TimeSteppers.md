# ReturnMapIterDT
At the moment we only have one custom time stepper, ReturnMapIterDT, which reduces the tilmestep based on the number of iterations taken by the returnMap algorithm (for mechanics). This is a pre-emptive way to avoid a simulation to crash when the maximum allowed number of returnMap iterations is reached. In time, MOOSE should/will propose a way to interact with libmesh and restart the iteration with a smaller timestep when that maximum number of iteration is reached, but for the moment the simulation crashes, hence the need for this custom time stepper.

## How to use it?
This time stepper works with a postprocessor which monitors the maximum number of iteration of the returnMap algorithm over the whole mesh. It can then cut the time step by multiplying it by *ratio* (e.g. 0.5) if the maximum number of iteration is above *max_iter* or divide by that *ratio* if the maximum number of iteration is below *min_iter*.

For example, create an AuxVariable...

    [./returnmap_iter]
      order = CONSTANT
      family = MONOMIAL
      block = 0
    [../]

... to use in an AuxKernel...

    [./returnmap_iter]
      type = MaterialRealAux
      variable = returnmap_iter
      property = returnmap_iter
      block = 0
    [../]

... which will define a PostProcessor...

    [./max_returnmap_iter]
      type = ElementExtremeValue
      variable = returnmap_iter
    [../]

... that is required by the TimeStepper:

    [./TimeStepper]
      type = ReturnMapIterDT
      dt = 1e-3
      min_iter = 10
      ratio = 0.5
      max_iter = 20
      dt_max = 1e-3
      postprocessor = max_returnmap_iter
      dt_min = 1e-5
    [../]