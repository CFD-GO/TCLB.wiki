

## Description
d2q9

## Details
[Model description files](Model-description) files for this model:
[Dynamics.c](https://github.com/llaniewski/TCLB/blob/develop/src/d2q9/Dynamics.c.Rt)
[Dynamics.R](https://github.com/llaniewski/TCLB/blob/develop/src/d2q9/Dynamics.R)

### [Zonal Settings](Settings)

| Name | Comment |
| --- | --- |
|`Velocity`|inlet/outlet/init velocity|
|`Density`|inlet/outlet/init density|
|`PressureLossInObj`|Weight of [pressure loss] in objective|
|`OutletFluxInObj`|Weight of [pressure loss] in objective|
|`InletFluxInObj`|Weight of [pressure loss] in objective|



### [Global Settings](Settings)

| Name | Derived | Comment |
| --- | --- | --- |
| `omega` | `1.0/(3*nu + 0.5)` | one over relaxation time |
| `nu` | | viscosity |
| `Threshold` | | Parameters threshold |

asdasd [Quantities][] adasd
asdasd [All Quantities](Quantities) asdasd

