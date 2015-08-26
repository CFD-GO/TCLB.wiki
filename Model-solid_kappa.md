

## Description
solid_kappa

## Details
[Model description files](Model description) files for this model:
[Dynamics.c](https://github.com/llaniewski/TCLB/blob/develop/src/solid_kappa/Dynamics.c.Rt)
[Dynamics.R](https://github.com/llaniewski/TCLB/blob/develop/src/solid_kappa/Dynamics.R)

### [Zonal Settings](Settings)

| Name | Comment |
| --- | --- |
|`Velocity`|fluid velocity|
|`Pressure`|pressure|
|`Temperature`|temperature|
|`Concentration`|concentration|
|`Theta0`|Angle of preferential growth|
|`OutFluxInObj`|Weight of [OutFlux] in objective|
|`MaterialInObj`|Weight of [Material] in objective|


### [Global Settings](Settings)

| Name | Derived | Comment |
| --- | --- | --- |
|`nu`||viscosity|
|`FluidAlfa`||inlet density|
|`SoluteDiffusion`||Solute diffusion coefficient in liquid|
|`C0`||Concentration 0|
|`Teq`||Equilibrium temperature at interface|
|`PartitionCoef`||Partition coefficient k|
|`LiquidusSlope`||Liquidus slope m|
|`GTCoef`||Gibbs-Thomson coefficient gamma|
|`SurfaceAnisotropy`||Degree of anisotropy of surface energy|
|`SoluteCapillar`||Solutal capillary length d_0|
|`Threshold`||Parameters threshold|

### [Exported Quantities](Quantities) (VTK, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`C`|`1`|C|
|`Ct`|`1`|Ct|
|`Cl_eq`|`1`|Cl_eq|
|`Solid`|`1`|Solid|
|`K`|`1/m`|K|
|`Theta`|`1`|Theta|
|`N`|`1`|N|

#### [Exported Global Integrals](Globals) (CSV, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`OutFlux`|`1`|OutFlux|
|`Material`|`1`|Material|
|`Objective`|`1`|Objective function|

### [Node Types](Node-Types)

| Group | Types |
| --- | --- |
|ADDITIONALS|Heater, ForceTemperature, ForceConcentration, Seed|
|BOUNDARY|Wall, Solid, WVelocity, WPressure, WPressureL, EPressure, EVelocity|
|COLLISION|BGK, MRT|
|DESIGNSPACE|DesignSpace|
|NONE|None|
|OBJECTIVE|Inlet, Outlet, Obj|
|SETTINGZONE|DefaultZone|

### [Solved fields](Fields)

| Name | Access pattern | Comment |
| --- | --- | --- |
|`h[0]`|![stencil](images/st_a1p0p0p0p0p0p0.png)|h[0]|
|`h[1]`|![stencil](images/st_a1n1p0p0n1p0p0.png)|h[1]|
|`h[2]`|![stencil](images/st_a1p0n1p0p0n1p0.png)|h[2]|
|`h[3]`|![stencil](images/st_a1p1p0p0p1p0p0.png)|h[3]|
|`h[4]`|![stencil](images/st_a1p0p1p0p0p1p0.png)|h[4]|
|`h[5]`|![stencil](images/st_a1n1n1p0n1n1p0.png)|h[5]|
|`h[6]`|![stencil](images/st_a1p1n1p0p1n1p0.png)|h[6]|
|`h[7]`|![stencil](images/st_a1p1p1p0p1p1p0.png)|h[7]|
|`h[8]`|![stencil](images/st_a1n1p1p0n1p1p0.png)|h[8]|
|`fi_s`|![stencil](images/st_a1n1n1p0p1p1p0.png)|solidification|
|`fi_g`|![stencil](images/st_a1n1n1p0p1p1p0.png)|solidification|
|`nx`|![stencil](images/st_a1n1n1p0p1p1p0.png)|normal|
|`ny`|![stencil](images/st_a1n1n1p0p1p1p0.png)|normal|
|`Cs`|![stencil](images/st_a1p0p0p0p0p0p0.png)|Cs|

### [Densities - default accessors](Densities)

| Name | [Field](Fields) | Pulling field from | Comment |
| --- | --- | --- | --- |
|`h[0]`|h[0]|![stencil](images/st_a1p0p0p0p0p0p0.png)|h[0]|
|`h[1]`|h[1]|![stencil](images/st_a1p1p0p0p1p0p0.png)|h[1]|
|`h[2]`|h[2]|![stencil](images/st_a1p0p1p0p0p1p0.png)|h[2]|
|`h[3]`|h[3]|![stencil](images/st_a1n1p0p0n1p0p0.png)|h[3]|
|`h[4]`|h[4]|![stencil](images/st_a1p0n1p0p0n1p0.png)|h[4]|
|`h[5]`|h[5]|![stencil](images/st_a1p1p1p0p1p1p0.png)|h[5]|
|`h[6]`|h[6]|![stencil](images/st_a1n1p1p0n1p1p0.png)|h[6]|
|`h[7]`|h[7]|![stencil](images/st_a1n1n1p0n1n1p0.png)|h[7]|
|`h[8]`|h[8]|![stencil](images/st_a1p1n1p0p1n1p0.png)|h[8]|
|`fi_s`|fi_s|![stencil](images/st_a1p0p0p0p0p0p0.png)|fi_s|
|`Cs`|Cs|![stencil](images/st_a1p0p0p0p0p0p0.png)|Cs|

### [Action stages](Stages)

| Name | Main procedure | Preloaded densities | Pushed fields |
| --- | --- | --- | --- |
|BaseIteration|Run|h[0], h[1], h[2], h[3], h[4], h[5], h[6], h[7], h[8], fi_s, Cs|h[0], h[1], h[2], h[3], h[4], h[5], h[6], h[7], h[8], fi_s, Cs|
|CalcNorm|CalcNorm|_none_|nx, ny|
|CalcSmooth|CalcSmooth|_none_|fi_g|
|BaseInit|Init|_none_|h[0], h[1], h[2], h[3], h[4], h[5], h[6], h[7], h[8], fi_s, Cs|


### [Actions](Stages)

| Name | Stages |
| --- | --- |
|Iteration|BaseIteration, CalcSmooth, CalcNorm|
|Init|BaseInit, CalcSmooth, CalcNorm|

