

## Description
d2q9_ms

## Details
[Model description files](Model description) files for this model:
[Dynamics.c](https://github.com/llaniewski/TCLB/blob/develop/src/d2q9_ms/Dynamics.c.Rt)
[Dynamics.R](https://github.com/llaniewski/TCLB/blob/develop/src/d2q9_ms/Dynamics.R)

### [Zonal Settings](Settings)

| Name | Comment |
| --- | --- |
|`Velocity`|inlet/outlet/init velocity|
|`Density`|inlet/outlet/init density|
|`PressureLossInObj`|Weight of [pressure loss] in objective|


### [Global Settings](Settings)

| Name | Derived | Comment |
| --- | --- | --- |
|`omega`|1.0/(3*nu + 0.5)|one over relaxation time|
|`nu`||viscosity|
|`LiquidDensity`||Density of liquid phase|
|`VaporDensity`||Density of vapor phase|
|`Beta`||Beta of Lee model|
|`Kappa`||Capilarity|
|`Threshold`||Parameters threshold|

### [Exported Quantities](Quantities) (VTK, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`Rho`|`kg/m3`|Rho|
|`P`|`Pa`|P|
|`U`|`m/s`|U|
|`Mu`|`kg/m3`|Mu|

#### [Exported Global Integrals](Globals) (CSV, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`PressureLoss`|`1`|pressure loss|
|`Objective`|`1`|Objective function|

### [Node Types](Node-Types)

| Group | Types |
| --- | --- |
|BOUNDARY|Wall, Solid, WVelocity, WPressure, WPressureL, EPressure, EVelocity|
|COLLISION|BGK, MRT|
|DESIGNSPACE|DesignSpace|
|NONE|None|
|OBJECTIVE|Inlet, Outlet|
|SETTINGZONE|DefaultZone|

### [Solved fields](Fields)

| Name | Access pattern | Comment |
| --- | --- | --- |
|`f0`|![stencil](images/st_a3p0p0p0p0p0p0.png)|f0|
|`f1`|![stencil](images/st_a3n1p0p0n1p0p0.png)|f0|
|`f2`|![stencil](images/st_a3n1n1p0n1n1p0.png)|f0|
|`f3`|![stencil](images/st_a3n3n1p0n3n1p0.png)|f0|
|`f4`|![stencil](images/st_a3n3p0p0n3p0p0.png)|f0|
|`f5`|![stencil](images/st_a3n3n3p0n3n3p0.png)|f0|
|`f6`|![stencil](images/st_a3p0n1p0p0n1p0.png)|f0|
|`f7`|![stencil](images/st_a3n1n3p0n1n3p0.png)|f0|
|`f8`|![stencil](images/st_a3p0n3p0p0n3p0.png)|f0|
|`f9`|![stencil](images/st_a3p1p0p0p1p0p0.png)|f0|
|`f10`|![stencil](images/st_a3p1n1p0p1n1p0.png)|f0|
|`f11`|![stencil](images/st_a3p3n1p0p3n1p0.png)|f0|
|`f12`|![stencil](images/st_a3p3p0p0p3p0p0.png)|f0|
|`f13`|![stencil](images/st_a3p3n3p0p3n3p0.png)|f0|
|`f14`|![stencil](images/st_a3p1n3p0p1n3p0.png)|f0|
|`f15`|![stencil](images/st_a3n1p1p0n1p1p0.png)|f0|
|`f16`|![stencil](images/st_a3n3p1p0n3p1p0.png)|f0|
|`f17`|![stencil](images/st_a3n3p3p0n3p3p0.png)|f0|
|`f18`|![stencil](images/st_a3p0p1p0p0p1p0.png)|f0|
|`f19`|![stencil](images/st_a3n1p3p0n1p3p0.png)|f0|
|`f20`|![stencil](images/st_a3p0p3p0p0p3p0.png)|f0|
|`f21`|![stencil](images/st_a3p1p1p0p1p1p0.png)|f0|
|`f22`|![stencil](images/st_a3p3p1p0p3p1p0.png)|f0|
|`f23`|![stencil](images/st_a3p3p3p0p3p3p0.png)|f0|
|`f24`|![stencil](images/st_a3p1p3p0p1p3p0.png)|f0|
|`Rho`|![stencil](images/st_a3n1n1p0p1p1p0.png)|Rho|
|`Mu`|![stencil](images/st_a3n1n1p0p1p1p0.png)|Mu|

### [Densities - default accessors](Densities)

| Name | [Field](Fields) | Pulling field from | Comment |
| --- | --- | --- | --- |
|`f0`|f0|![stencil](images/st_a3p0p0p0p0p0p0.png)|f0|
|`f1`|f1|![stencil](images/st_a3p1p0p0p1p0p0.png)|f0|
|`f2`|f2|![stencil](images/st_a3p1p1p0p1p1p0.png)|f0|
|`f3`|f3|![stencil](images/st_a3p3p1p0p3p1p0.png)|f0|
|`f4`|f4|![stencil](images/st_a3p3p0p0p3p0p0.png)|f0|
|`f5`|f5|![stencil](images/st_a3p3p3p0p3p3p0.png)|f0|
|`f6`|f6|![stencil](images/st_a3p0p1p0p0p1p0.png)|f0|
|`f7`|f7|![stencil](images/st_a3p1p3p0p1p3p0.png)|f0|
|`f8`|f8|![stencil](images/st_a3p0p3p0p0p3p0.png)|f0|
|`f9`|f9|![stencil](images/st_a3n1p0p0n1p0p0.png)|f0|
|`f10`|f10|![stencil](images/st_a3n1p1p0n1p1p0.png)|f0|
|`f11`|f11|![stencil](images/st_a3n3p1p0n3p1p0.png)|f0|
|`f12`|f12|![stencil](images/st_a3n3p0p0n3p0p0.png)|f0|
|`f13`|f13|![stencil](images/st_a3n3p3p0n3p3p0.png)|f0|
|`f14`|f14|![stencil](images/st_a3n1p3p0n1p3p0.png)|f0|
|`f15`|f15|![stencil](images/st_a3p1n1p0p1n1p0.png)|f0|
|`f16`|f16|![stencil](images/st_a3p3n1p0p3n1p0.png)|f0|
|`f17`|f17|![stencil](images/st_a3p3n3p0p3n3p0.png)|f0|
|`f18`|f18|![stencil](images/st_a3p0n1p0p0n1p0.png)|f0|
|`f19`|f19|![stencil](images/st_a3p1n3p0p1n3p0.png)|f0|
|`f20`|f20|![stencil](images/st_a3p0n3p0p0n3p0.png)|f0|
|`f21`|f21|![stencil](images/st_a3n1n1p0n1n1p0.png)|f0|
|`f22`|f22|![stencil](images/st_a3n3n1p0n3n1p0.png)|f0|
|`f23`|f23|![stencil](images/st_a3n3n3p0n3n3p0.png)|f0|
|`f24`|f24|![stencil](images/st_a3n1n3p0n1n3p0.png)|f0|

### [Action stages](Stages)

| Name | Main procedure | Preloaded densities | Pushed fields |
| --- | --- | --- | --- |
|BaseIteration|Run|f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, f13, f14, f15, f16, f17, f18, f19, f20, f21, f22, f23, f24|f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, f13, f14, f15, f16, f17, f18, f19, f20, f21, f22, f23, f24|
|CalcRho|CalcRho|f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, f13, f14, f15, f16, f17, f18, f19, f20, f21, f22, f23, f24|Rho|
|CalcMu|CalcMu|_none_|Mu|
|BaseInit|Init|_none_|f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, f13, f14, f15, f16, f17, f18, f19, f20, f21, f22, f23, f24|


### [Actions](Stages)

| Name | Stages |
| --- | --- |
|Iteration|BaseIteration, CalcRho, CalcMu|
|Init|BaseInit, CalcRho, CalcMu|

