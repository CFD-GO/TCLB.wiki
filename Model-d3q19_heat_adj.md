

## Description
d3q19_heat_adj

## Details
[Model description files](Model description) files for this model:
[Dynamics.c](https://github.com/llaniewski/TCLB/blob/develop/src/d3q19_heat_adj/Dynamics.c.Rt)
[Dynamics.R](https://github.com/llaniewski/TCLB/blob/develop/src/d3q19_heat_adj/Dynamics.R)

### [Zonal Settings](Settings)

| Name | Comment |
| --- | --- |
|`HeatFluxInObj`|Weight of [Flux of heat] in objective|
|`HeatSquareFluxInObj`|Weight of [Flux of temperature squered] in objective|
|`FluxInObj`|Weight of [Volume flux] in objective|
|`TemperatureInObj`|Weight of [Integral of temperature] in objective|
|`HighTemperatureInObj`|Weight of [Penalty for high temperature] in objective|
|`LowTemperatureInObj`|Weight of [Penalty for low temperature] in objective|
|`MaterialPenaltyInObj`|Weight of [Quadratic penalty for intermediate material parameter] in objective|


### [Global Settings](Settings)

| Name | Derived | Comment |
| --- | --- | --- |
|`omega`|1.0/(3*nu + 0.5)|One over relaxation time|
|`nu`||Viscosity|
|`InletVelocity`||Inlet velocity|
|`InletPressure`||Inlet pressure|
|`InletDensity`|1.0+InletPressure*3|Inlet density|
|`InletTemperature`||Inlet temperature|
|`HeaterTemperature`||Temperature of the heater|
|`LimitTemperature`||Limit temperature for penalties|
|`FluidAlpha`||Heat conductivity of fluid|
|`SolidAlpha`||Heat conductivity of solid|
|`HeatSource`||Heat input at heat source|
|`Inertia`||Inertia of the transport equation|
|`Buoyancy`||Buoyancy coefficient of temperature|
|`PorocityGamma`|1.0 - exp(PorocityTheta)|Gamma in hiperbolic transformation of porocity (-infty,1)|
|`PorocityTheta`||Theta in hiperbolic transformation of porocity|
|`Descent`||Optimization Descent|
|`GradientSmooth`||Gradient smoothing in OptSolve|
|`Threshold`||Parameters threshold|

### [Exported Quantities](Quantities) (VTK, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`P`|`Pa`|P|
|`U`|`m/s`|U|
|`T`|`K`|T|
|`W`|`1`|W|
|`WB`|`1`|WB|

#### [Exported Global Integrals](Globals) (CSV, etc)

| Name | [Unit](Units) | Comment |
| --- | --- | --- |
|`HeatFlux`|`Km3/s`|Flux of heat|
|`HeatSquareFlux`|`K2m3/s`|Flux of temperature squered|
|`Flux`|`m3/s`|Volume flux|
|`Temperature`|`K`|Integral of temperature|
|`HighTemperature`|`1`|Penalty for high temperature|
|`LowTemperature`|`1`|Penalty for low temperature|
|`MaterialPenalty`|`m3`|Quadratic penalty for intermediate material parameter|
|`omega_D`|`1`|Gradient of objective with respect to [One over relaxation time]|
|`nu_D`|`1`|Gradient of objective with respect to [Viscosity]|
|`InletVelocity_D`|`1`|Gradient of objective with respect to [Inlet velocity]|
|`InletPressure_D`|`1`|Gradient of objective with respect to [Inlet pressure]|
|`InletDensity_D`|`1`|Gradient of objective with respect to [Inlet density]|
|`InletTemperature_D`|`1`|Gradient of objective with respect to [Inlet temperature]|
|`HeaterTemperature_D`|`1`|Gradient of objective with respect to [Temperature of the heater]|
|`LimitTemperature_D`|`1`|Gradient of objective with respect to [Limit temperature for penalties]|
|`FluidAlpha_D`|`1`|Gradient of objective with respect to [Heat conductivity of fluid]|
|`SolidAlpha_D`|`1`|Gradient of objective with respect to [Heat conductivity of solid]|
|`HeatSource_D`|`1`|Gradient of objective with respect to [Heat input at heat source]|
|`Inertia_D`|`1`|Gradient of objective with respect to [Inertia of the transport equation]|
|`Buoyancy_D`|`1`|Gradient of objective with respect to [Buoyancy coefficient of temperature]|
|`PorocityGamma_D`|`1`|Gradient of objective with respect to [Gamma in hiperbolic transformation of porocity (-infty,1)]|
|`PorocityTheta_D`|`1`|Gradient of objective with respect to [Theta in hiperbolic transformation of porocity]|
|`AdjointRes`|`1`|square L2 norm of adjoint change|
|`Objective`|`1`|Objective function|

### [Node Types](Node-Types)

| Group | Types |
| --- | --- |
|ADDITIONALS|Heater, HeatSource|
|BOUNDARY|Wall, Solid, WVelocity, WPressure, WPressureL, EPressure, EVelocity|
|COLLISION|BGK, MRT|
|DESIGNSPACE|DesignSpace|
|NONE|None|
|OBJECTIVE|Inlet, Outlet, Thermometer|
|SETTINGZONE|DefaultZone|

### [Solved fields](Fields)

| Name | Access pattern | Comment |
| --- | --- | --- |
|`f0`|![stencil](images/st_b1p0p0p0p0p0p0.png)|density F 0|
|`f1`|![stencil](images/st_b1n1p0p0n1p0p0.png)|density F 1|
|`f2`|![stencil](images/st_b1p1p0p0p1p0p0.png)|density F 2|
|`f3`|![stencil](images/st_b1p0n1p0p0n1p0.png)|density F 3|
|`f4`|![stencil](images/st_b1p0p1p0p0p1p0.png)|density F 4|
|`f5`|![stencil](images/st_b1p0p0n1p0p0n1.png)|density F 5|
|`f6`|![stencil](images/st_b1p0p0p1p0p0p1.png)|density F 6|
|`f7`|![stencil](images/st_b1n1n1p0n1n1p0.png)|density F 7|
|`f8`|![stencil](images/st_b1p1n1p0p1n1p0.png)|density F 8|
|`f9`|![stencil](images/st_b1n1p1p0n1p1p0.png)|density F 9|
|`f10`|![stencil](images/st_b1p1p1p0p1p1p0.png)|density F 10|
|`f11`|![stencil](images/st_b1n1p0n1n1p0n1.png)|density F 11|
|`f12`|![stencil](images/st_b1p1p0n1p1p0n1.png)|density F 12|
|`f13`|![stencil](images/st_b1n1p0p1n1p0p1.png)|density F 13|
|`f14`|![stencil](images/st_b1p1p0p1p1p0p1.png)|density F 14|
|`f15`|![stencil](images/st_b1p0n1n1p0n1n1.png)|density F 15|
|`f16`|![stencil](images/st_b1p0p1n1p0p1n1.png)|density F 16|
|`f17`|![stencil](images/st_b1p0n1p1p0n1p1.png)|density F 17|
|`f18`|![stencil](images/st_b1p0p1p1p0p1p1.png)|density F 18|
|`T0`|![stencil](images/st_b1p0p0p0p0p0p0.png)|density T 0|
|`T1`|![stencil](images/st_b1n1p0p0n1p0p0.png)|density T 1|
|`T2`|![stencil](images/st_b1p1p0p0p1p0p0.png)|density T 2|
|`T3`|![stencil](images/st_b1p0n1p0p0n1p0.png)|density T 3|
|`T4`|![stencil](images/st_b1p0p1p0p0p1p0.png)|density T 4|
|`T5`|![stencil](images/st_b1p0p0n1p0p0n1.png)|density T 5|
|`T6`|![stencil](images/st_b1p0p0p1p0p0p1.png)|density T 6|
|`w`|![stencil](images/st_b1p0p0p0p0p0p0.png)|weight fluid-solid|

### [Densities - default accessors](Densities)

| Name | [Field](Fields) | Pulling field from | Comment |
| --- | --- | --- | --- |
|`f0`|f0|![stencil](images/st_b1p0p0p0p0p0p0.png)|density F 0|
|`f1`|f1|![stencil](images/st_b1p1p0p0p1p0p0.png)|density F 1|
|`f2`|f2|![stencil](images/st_b1n1p0p0n1p0p0.png)|density F 2|
|`f3`|f3|![stencil](images/st_b1p0p1p0p0p1p0.png)|density F 3|
|`f4`|f4|![stencil](images/st_b1p0n1p0p0n1p0.png)|density F 4|
|`f5`|f5|![stencil](images/st_b1p0p0p1p0p0p1.png)|density F 5|
|`f6`|f6|![stencil](images/st_b1p0p0n1p0p0n1.png)|density F 6|
|`f7`|f7|![stencil](images/st_b1p1p1p0p1p1p0.png)|density F 7|
|`f8`|f8|![stencil](images/st_b1n1p1p0n1p1p0.png)|density F 8|
|`f9`|f9|![stencil](images/st_b1p1n1p0p1n1p0.png)|density F 9|
|`f10`|f10|![stencil](images/st_b1n1n1p0n1n1p0.png)|density F 10|
|`f11`|f11|![stencil](images/st_b1p1p0p1p1p0p1.png)|density F 11|
|`f12`|f12|![stencil](images/st_b1n1p0p1n1p0p1.png)|density F 12|
|`f13`|f13|![stencil](images/st_b1p1p0n1p1p0n1.png)|density F 13|
|`f14`|f14|![stencil](images/st_b1n1p0n1n1p0n1.png)|density F 14|
|`f15`|f15|![stencil](images/st_b1p0p1p1p0p1p1.png)|density F 15|
|`f16`|f16|![stencil](images/st_b1p0n1p1p0n1p1.png)|density F 16|
|`f17`|f17|![stencil](images/st_b1p0p1n1p0p1n1.png)|density F 17|
|`f18`|f18|![stencil](images/st_b1p0n1n1p0n1n1.png)|density F 18|
|`T0`|T0|![stencil](images/st_b1p0p0p0p0p0p0.png)|density T 0|
|`T1`|T1|![stencil](images/st_b1p1p0p0p1p0p0.png)|density T 1|
|`T2`|T2|![stencil](images/st_b1n1p0p0n1p0p0.png)|density T 2|
|`T3`|T3|![stencil](images/st_b1p0p1p0p0p1p0.png)|density T 3|
|`T4`|T4|![stencil](images/st_b1p0n1p0p0n1p0.png)|density T 4|
|`T5`|T5|![stencil](images/st_b1p0p0p1p0p0p1.png)|density T 5|
|`T6`|T6|![stencil](images/st_b1p0p0n1p0p0n1.png)|density T 6|
|`w`|w|![stencil](images/st_b1p0p0p0p0p0p0.png)|weight fluid-solid|

### [Action stages](Stages)

| Name | Main procedure | Preloaded densities | Pushed fields |
| --- | --- | --- | --- |
|BaseIteration|Run|f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, f13, f14, f15, f16, f17, f18, T0, T1, T2, T3, T4, T5, T6, w|f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, f13, f14, f15, f16, f17, f18, T0, T1, T2, T3, T4, T5, T6, w|
|BaseInit|Init|_none_|f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, f13, f14, f15, f16, f17, f18, T0, T1, T2, T3, T4, T5, T6, w|


### [Actions](Stages)

| Name | Stages |
| --- | --- |
|Iteration|BaseIteration|
|Init|BaseInit|

