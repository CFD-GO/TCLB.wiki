

## Description
d3q19_fill

## Details
[Model description files](Model description) files for this model:
[Dynamics.c](https://github.com/llaniewski/TCLB/blob/develop/src/d3q19_fill/Dynamics.c.Rt)
[Dynamics.R](https://github.com/llaniewski/TCLB/blob/develop/src/d3q19_fill/Dynamics.R)

### [Zonal Settings](Settings)

| Name | Comment |
| --- | --- |
|`SumInObj`|Weight of [sum] in objective|
|`AllInObj`|Weight of [sum] in objective|
|`WallsInObj`|Weight of [sum] in objective|


### [Global Settings](Settings)

| Name | Derived | Comment |
| --- | --- | --- |
|`Threshold`||Parameters threshold|

### [Exported Quantities](Quantities) (VTK, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`Rho`|`1`|Rho|

#### [Exported Global Integrals](Globals) (CSV, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`Sum`|`1`|sum|
|`All`|`1`|sum|
|`Walls`|`1`|sum|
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
|`f1`|![stencil](images/st_b1n1p0p0n1p0p0.png)|density F 1|
|`f2`|![stencil](images/st_b1p1p0p0p1p0p0.png)|density F 2|
|`f3`|![stencil](images/st_b1p0n1p0p0n1p0.png)|density F 3|
|`f4`|![stencil](images/st_b1p0p1p0p0p1p0.png)|density F 4|
|`f5`|![stencil](images/st_b1p0p0n1p0p0n1.png)|density F 5|
|`f6`|![stencil](images/st_b1p0p0p1p0p0p1.png)|density F 6|

### [Densities - default accessors](Densities)

| Name | [Field](Fields) | Pulling field from | Comment |
| --- | --- | --- | --- |
|`f1`|f1|![stencil](images/st_b1p1p0p0p1p0p0.png)|density F 1|
|`f2`|f2|![stencil](images/st_b1n1p0p0n1p0p0.png)|density F 2|
|`f3`|f3|![stencil](images/st_b1p0p1p0p0p1p0.png)|density F 3|
|`f4`|f4|![stencil](images/st_b1p0n1p0p0n1p0.png)|density F 4|
|`f5`|f5|![stencil](images/st_b1p0p0p1p0p0p1.png)|density F 5|
|`f6`|f6|![stencil](images/st_b1p0p0n1p0p0n1.png)|density F 6|

### [Action stages](Stages)

| Name | Main procedure | Preloaded densities | Pushed fields |
| --- | --- | --- | --- |
|BaseIteration|Run|f1, f2, f3, f4, f5, f6|f1, f2, f3, f4, f5, f6|
|BaseInit|Init|_none_|f1, f2, f3, f4, f5, f6|


### [Actions](Stages)

| Name | Stages |
| --- | --- |
|Iteration|BaseIteration|
|Init|BaseInit|

