

## Description
diff_test

## Details
[Model description files](Model description) files for this model:
[Dynamics.c](https://github.com/llaniewski/TCLB/blob/develop/src/diff_test/Dynamics.c.Rt)
[Dynamics.R](https://github.com/llaniewski/TCLB/blob/develop/src/diff_test/Dynamics.R)

### [Zonal Settings](Settings)

| Name | Comment |
| --- | --- |
|`TotalHeatInObj`|Weight of [total diff] in objective|


### [Global Settings](Settings)

| Name | Derived | Comment |
| --- | --- | --- |
|`Alpha`||coeff|
|`Descent`||Optimization Descent|
|`GradientSmooth`||Gradient smoothing in OptSolve|
|`Threshold`||Parameters threshold|

### [Exported Quantities](Quantities) (VTK, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`T`|`1`|T|
|`W`|`1`|W|
|`WB`|`1`|WB|
|`TB`|`1`|TB|

#### [Exported Global Integrals](Globals) (CSV, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`TotalHeat`|`1`|total diff|
|`Alpha_D`|`1`|Gradient of objective with respect to [coeff]|
|`AdjointRes`|`1`|square L2 norm of adjoint change|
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
|`f0`|![stencil](images/st_a1p0p0p0p0p0p0.png)|f0|
|`f1`|![stencil](images/st_a1n1p0p0n1p0p0.png)|f1|
|`f2`|![stencil](images/st_a1p0n1p0p0n1p0.png)|f2|
|`f3`|![stencil](images/st_a1p1p0p0p1p0p0.png)|f3|
|`f4`|![stencil](images/st_a1p0p1p0p0p1p0.png)|f4|
|`w`|![stencil](images/st_a1p0p0p0p0p0p0.png)|w|

### [Densities - default accessors](Densities)

| Name | [Field](Fields) | Pulling field from | Comment |
| --- | --- | --- | --- |
|`f0`|f0|![stencil](images/st_a1p0p0p0p0p0p0.png)|f0|
|`f1`|f1|![stencil](images/st_a1p1p0p0p1p0p0.png)|f1|
|`f2`|f2|![stencil](images/st_a1p0p1p0p0p1p0.png)|f2|
|`f3`|f3|![stencil](images/st_a1n1p0p0n1p0p0.png)|f3|
|`f4`|f4|![stencil](images/st_a1p0n1p0p0n1p0.png)|f4|
|`w`|w|![stencil](images/st_a1p0p0p0p0p0p0.png)|w|

### [Action stages](Stages)

| Name | Main procedure | Preloaded densities | Pushed fields |
| --- | --- | --- | --- |
|BaseIteration|Run|f0, f1, f2, f3, f4, w|f0, f1, f2, f3, f4, w|
|BaseInit|Init|_none_|f0, f1, f2, f3, f4, w|


### [Actions](Stages)

| Name | Stages |
| --- | --- |
|Iteration|BaseIteration|
|Init|BaseInit|

