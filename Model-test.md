

## Description
test

## Details
[Model description files](Model description) files for this model:
[Dynamics.c](https://github.com/llaniewski/TCLB/blob/develop/src/test/Dynamics.c.Rt)
[Dynamics.R](https://github.com/llaniewski/TCLB/blob/develop/src/test/Dynamics.R)

### [Zonal Settings](Settings)

| Name | Comment |
| --- | --- |
|`PressureLossInObj`|Weight of [pressure loss] in objective|


### [Global Settings](Settings)

| Name | Derived | Comment |
| --- | --- | --- |
|`omega`|1.0/(3*nu + 0.5)|one over relaxation time|
|`nu`||viscosity|
|`InletVelocity`||inlet velocity|
|`InletPressure`||inlet pressure|
|`InletDensity`|1.0+InletPressure/3|inlet density|
|`Threshold`||Parameters threshold|

### [Exported Quantities](Quantities) (VTK, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`F_A`|`K`|F_A|
|`F_B`|`K`|F_B|
|`F_C`|`K`|F_C|
|`F_D`|`K`|F_D|
|`F_E`|`K`|F_E|
|`F_F`|`K`|F_F|
|`F_G`|`K`|F_G|
|`F_H`|`K`|F_H|
|`F_I`|`K`|F_I|
|`F_J`|`K`|F_J|
|`F_K`|`K`|F_K|
|`F_L`|`K`|F_L|
|`F_M`|`K`|F_M|
|`F_N`|`K`|F_N|
|`F_O`|`K`|F_O|
|`F_P`|`K`|F_P|
|`F_Q`|`K`|F_Q|
|`F_R`|`K`|F_R|
|`F_S`|`K`|F_S|
|`F_T`|`K`|F_T|
|`F_U`|`K`|F_U|
|`F_V`|`K`|F_V|
|`F_W`|`K`|F_W|
|`F_X`|`K`|F_X|
|`F_Y`|`K`|F_Y|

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
|`f_a`|![stencil](images/st_a2n2n2p0p0p0p0.png)|f_a|
|`f_b`|![stencil](images/st_a2n1n2p0p0p0p0.png)|f_b|
|`f_c`|![stencil](images/st_a2p0n2p0p0p0p0.png)|f_c|
|`f_d`|![stencil](images/st_a2p0n2p0p1p0p0.png)|f_d|
|`f_e`|![stencil](images/st_a2p0n2p0p2p0p0.png)|f_e|
|`f_f`|![stencil](images/st_a2n2n1p0p0p0p0.png)|f_f|
|`f_g`|![stencil](images/st_a2n1n1p0p0p0p0.png)|f_g|
|`f_h`|![stencil](images/st_a2p0n1p0p0p0p0.png)|f_h|
|`f_i`|![stencil](images/st_a2p0n1p0p1p0p0.png)|f_i|
|`f_j`|![stencil](images/st_a2p0n1p0p2p0p0.png)|f_j|
|`f_k`|![stencil](images/st_a2n2p0p0p0p0p0.png)|f_k|
|`f_l`|![stencil](images/st_a2n1p0p0p0p0p0.png)|f_l|
|`f_m`|![stencil](images/st_a2p0p0p0p0p0p0.png)|f_m|
|`f_n`|![stencil](images/st_a2p0p0p0p1p0p0.png)|f_n|
|`f_o`|![stencil](images/st_a2p0p0p0p2p0p0.png)|f_o|
|`f_p`|![stencil](images/st_a2n2p0p0p0p1p0.png)|f_p|
|`f_q`|![stencil](images/st_a2n1p0p0p0p1p0.png)|f_q|
|`f_r`|![stencil](images/st_a2p0p0p0p0p1p0.png)|f_r|
|`f_s`|![stencil](images/st_a2p0p0p0p1p1p0.png)|f_s|
|`f_t`|![stencil](images/st_a2p0p0p0p2p1p0.png)|f_t|
|`f_u`|![stencil](images/st_a2n2p0p0p0p2p0.png)|f_u|
|`f_v`|![stencil](images/st_a2n1p0p0p0p2p0.png)|f_v|
|`f_w`|![stencil](images/st_a2p0p0p0p0p2p0.png)|f_w|
|`f_x`|![stencil](images/st_a2p0p0p0p1p2p0.png)|f_x|
|`f_y`|![stencil](images/st_a2p0p0p0p2p2p0.png)|f_y|

### [Densities - default accessors](Densities)

| Name | [Field](Fields) | Pulling field from | Comment |
| --- | --- | --- | --- |
|`f_a`|f_a|![stencil](images/st_a2p1p2p0p1p2p0.png)|f_a|

### [Action stages](Stages)

| Name | Main procedure | Preloaded densities | Pushed fields |
| --- | --- | --- | --- |
|BaseIteration|Run|f_a|f_a, f_b, f_c, f_d, f_e, f_f, f_g, f_h, f_i, f_j, f_k, f_l, f_m, f_n, f_o, f_p, f_q, f_r, f_s, f_t, f_u, f_v, f_w, f_x, f_y|
|BaseInit|Init|_none_|f_a, f_b, f_c, f_d, f_e, f_f, f_g, f_h, f_i, f_j, f_k, f_l, f_m, f_n, f_o, f_p, f_q, f_r, f_s, f_t, f_u, f_v, f_w, f_x, f_y|


### [Actions](Stages)

| Name | Stages |
| --- | --- |
|Iteration|BaseIteration|
|Init|BaseInit|

