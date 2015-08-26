

## Description
d2q9_immiscible

## Details
[Model description files](Model description) files for this model:
[Dynamics.c](https://github.com/llaniewski/TCLB/blob/develop/src/d2q9_immiscible/Dynamics.c.Rt)
[Dynamics.R](https://github.com/llaniewski/TCLB/blob/develop/src/d2q9_immiscible/Dynamics.R)

### [Zonal Settings](Settings)

| Name | Comment |
| --- | --- |
|`InitC`|inlet composition|
|`MomentumXInObj`|Weight of [momentum] in objective|
|`MomentumYInObj`|Weight of [momentum] in objective|
|`MassInObj`|Weight of [mass] in objective|


### [Global Settings](Settings)

| Name | Derived | Comment |
| --- | --- | --- |
|`omega`|1.0/(3*nu + 0.5)|one over relaxation time|
|`nu`||viscosity|
|`InletVelocity`||inlet velocity|
|`InletPressure`||inlet pressure|
|`InletDensity`|1.0+InletPressure/3|inlet density|
|`OutletDensity`||inlet density|
|`WallDensity`||vapor/liquid density of wall|
|`GravitationY`||Gravitation in the direction of y|
|`GravitationX`||Gravitation in the direction of x|
|`MovingWallVelocity`||Velocity of the MovingWall|
|`WetDensity`||wet density|
|`DryDensity`||dry density|
|`Wetting`||wetting factor|
|`LiquidDensity`||Density of liquid phase|
|`GasDensity`||Density of vapor phase|
|`Beta`||Beta of Lee model|
|`Kappa`||Capilarity|
|`Threshold`||Parameters threshold|

### [Exported Quantities](Quantities) (VTK, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`Rho`|`kg/m3`|Rho|
|`U`|`m/s`|U|
|`Mu`|`kg/m3`|Mu|
|`P`|`Pa`|P|
|`C`|`1`|C|

#### [Exported Global Integrals](Globals) (CSV, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`MomentumX`|`1`|momentum|
|`MomentumY`|`1`|momentum|
|`Mass`|`1`|mass|
|`Objective`|`1`|Objective function|

### [Node Types](Node-Types)

| Group | Types |
| --- | --- |
|ADDITIONALS|Wet, Dry|
|BOUNDARY|Wall, Solid, WVelocity, WPressure, WPressureL, EPressure, EVelocity, MovingWall, ForcedMovingWall|
|COLLISION|BGK, MRT|
|DESIGNSPACE|DesignSpace|
|NONE|None|
|OBJECTIVE|Inlet, Outlet|
|SETTINGZONE|DefaultZone|

### [Solved fields](Fields)

| Name | Access pattern | Comment |
| --- | --- | --- |
|`g0`|![stencil](images/st_a2p0p0p0p0p0p0.png)|g0|
|`g1`|![stencil](images/st_a2n1p0p0n1p0p0.png)|g1|
|`g2`|![stencil](images/st_a2p0n1p0p0n1p0.png)|g2|
|`g3`|![stencil](images/st_a2p1p0p0p1p0p0.png)|g3|
|`g4`|![stencil](images/st_a2p0p1p0p0p1p0.png)|g4|
|`g5`|![stencil](images/st_a2n1n1p0n1n1p0.png)|g5|
|`g6`|![stencil](images/st_a2p1n1p0p1n1p0.png)|g6|
|`g7`|![stencil](images/st_a2p1p1p0p1p1p0.png)|g7|
|`g8`|![stencil](images/st_a2n1p1p0n1p1p0.png)|g8|
|`h0`|![stencil](images/st_a2p0p0p0p0p0p0.png)|h0|
|`h1`|![stencil](images/st_a2n1p0p0n1p0p0.png)|h1|
|`h2`|![stencil](images/st_a2p0n1p0p0n1p0.png)|h2|
|`h3`|![stencil](images/st_a2p1p0p0p1p0p0.png)|h3|
|`h4`|![stencil](images/st_a2p0p1p0p0p1p0.png)|h4|
|`h5`|![stencil](images/st_a2n1n1p0n1n1p0.png)|h5|
|`h6`|![stencil](images/st_a2p1n1p0p1n1p0.png)|h6|
|`h7`|![stencil](images/st_a2p1p1p0p1p1p0.png)|h7|
|`h8`|![stencil](images/st_a2n1p1p0n1p1p0.png)|h8|
|`C`|![stencil](images/st_a2n2n2p0p2p2p0.png)|C|
|`rho`|![stencil](images/st_a2n2n2p0p2p2p0.png)|rho|
|`mu`|![stencil](images/st_a2n2n2p0p2p2p0.png)|mu|
|`p`|![stencil](images/st_a2n2n2p0p2p2p0.png)|p|
|`ux`|![stencil](images/st_a2p0p0p0p0p0p0.png)|ux|
|`uy`|![stencil](images/st_a2p0p0p0p0p0p0.png)|uy|

### [Densities - default accessors](Densities)

| Name | [Field](Fields) | Pulling field from | Comment |
| --- | --- | --- | --- |
|`g0`|g0|![stencil](images/st_a2p0p0p0p0p0p0.png)|g0|
|`g1`|g1|![stencil](images/st_a2p1p0p0p1p0p0.png)|g1|
|`g2`|g2|![stencil](images/st_a2p0p1p0p0p1p0.png)|g2|
|`g3`|g3|![stencil](images/st_a2n1p0p0n1p0p0.png)|g3|
|`g4`|g4|![stencil](images/st_a2p0n1p0p0n1p0.png)|g4|
|`g5`|g5|![stencil](images/st_a2p1p1p0p1p1p0.png)|g5|
|`g6`|g6|![stencil](images/st_a2n1p1p0n1p1p0.png)|g6|
|`g7`|g7|![stencil](images/st_a2n1n1p0n1n1p0.png)|g7|
|`g8`|g8|![stencil](images/st_a2p1n1p0p1n1p0.png)|g8|
|`h0`|h0|![stencil](images/st_a2p0p0p0p0p0p0.png)|h0|
|`h1`|h1|![stencil](images/st_a2p1p0p0p1p0p0.png)|h1|
|`h2`|h2|![stencil](images/st_a2p0p1p0p0p1p0.png)|h2|
|`h3`|h3|![stencil](images/st_a2n1p0p0n1p0p0.png)|h3|
|`h4`|h4|![stencil](images/st_a2p0n1p0p0n1p0.png)|h4|
|`h5`|h5|![stencil](images/st_a2p1p1p0p1p1p0.png)|h5|
|`h6`|h6|![stencil](images/st_a2n1p1p0n1p1p0.png)|h6|
|`h7`|h7|![stencil](images/st_a2n1n1p0n1n1p0.png)|h7|
|`h8`|h8|![stencil](images/st_a2p1n1p0p1n1p0.png)|h8|
|`ux`|ux|![stencil](images/st_a2p0p0p0p0p0p0.png)|ux|
|`uy`|uy|![stencil](images/st_a2p0p0p0p0p0p0.png)|uy|

### [Action stages](Stages)

| Name | Main procedure | Preloaded densities | Pushed fields |
| --- | --- | --- | --- |
|BaseIteration|Run|g0, g1, g2, g3, g4, g5, g6, g7, g8, h0, h1, h2, h3, h4, h5, h6, h7, h8, ux, uy|g0, g1, g2, g3, g4, g5, g6, g7, g8, h0, h1, h2, h3, h4, h5, h6, h7, h8|
|CalcRho|CalcRho|h0, h1, h2, h3, h4, h5, h6, h7, h8|C, rho|
|CalcMu|CalcMu|_none_|mu|
|CalcU|CalcU|g0, g1, g2, g3, g4, g5, g6, g7, g8|p, ux, uy|
|InitF|InitF|_none_|g0, g1, g2, g3, g4, g5, g6, g7, g8, h0, h1, h2, h3, h4, h5, h6, h7, h8|


### [Actions](Stages)

| Name | Stages |
| --- | --- |
|Iteration|BaseIteration, CalcRho, CalcMu, CalcU|
|Init|InitF, CalcRho, CalcMu, CalcU|

