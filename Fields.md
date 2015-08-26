Fields are variables (for instance flow-variables, displacements, etc) that are stored in all mesh nodes. Model [[Dynamics|Model description#Dynamics.c]] can access these fields with an offset (e.g. `field_name(-1,0)`).
If a access pattern is repeating you can define a [[density|Densities]] that predefines a specific offset. Such densities are gathered, and the resulting memory access is optimized.
You can add a field with:
``` R
AddField( name="Name", dx=c(-1,0), dy=c(0,0), dz=c(-1,1), comment='Some comment')
```

## Densities

Densities are a kind of accessors. They are variables that are loaded from a [[field|Fields]] with a predefined offset. You can define density in [[Dynamics.R|Model description#Dynamics.R]] with:
``` R
AddDensity( name="Name", dx=1, dy=0, dz=0, comment='Some comment')
```
