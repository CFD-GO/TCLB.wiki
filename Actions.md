Action is a series of [[stages|Actions#Stages]] executed in a order. For now there are two meaningful actions:
- `Iteration`, which defines a single (primal) iteration
- `Init`, which defines the initialization procedure in each node

Actions can be defined in [[Dynamics.R|Model description#Dynamics.R]] by:
```R
AddAction("Iteration", c("BaseIteration","CalcRho","CalcNu"))
```

## Stages
Stages are specific functions in [[Dynamics.c|Model description#Dynamics.c]], for which we can define what [[Densities|Fields#Densities]] will be loaded and what [[Fields]] will be saved. Stages can be defined in [[Dynamics.R|Model description#Dynamics.R]] by:
```R
AddStage("BaseIteration", "Run", save=Fields$group == "f", load=DensityAll$group == "f")
AddStage("CalcRho", save="rho", load=DensityAll$group == "f")
AddStage("CalcNu", save="nu", load=FALSE)
```
