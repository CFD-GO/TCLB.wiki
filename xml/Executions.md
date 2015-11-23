#  Executions 
##  Solve 

```xml
<Solve .../>
```

Main solution element. It runs a prescribed number of iterations.
 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
##  Adjoint 

```xml
<Adjoint .../>
```

 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]), [[Executions]] ([[<code>&lt;Solve/&gt;</code>|Executions#Solve]], [[<code>&lt;Adjoint/&gt;</code>|Executions#Adjoint]], [[<code>&lt;Optimize/&gt;</code>|Executions#Optimize]], [[<code>&lt;Threshold/&gt;</code>|Executions#Threshold]], [[<code>&lt;ThresholdNow/&gt;</code>|Executions#ThresholdNow]], [[<code>&lt;Repeat/&gt;</code>|Executions#Repeat]], [[<code>&lt;Control/&gt;</code>|Executions#Control]], [[<code>&lt;SyntheticTurbulence/&gt;</code>|Executions#SyntheticTurbulence]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
##  Optimize 

```xml
<Optimize .../>
```

 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]), [[Executions]] ([[<code>&lt;Solve/&gt;</code>|Executions#Solve]], [[<code>&lt;Adjoint/&gt;</code>|Executions#Adjoint]], [[<code>&lt;Optimize/&gt;</code>|Executions#Optimize]], [[<code>&lt;Threshold/&gt;</code>|Executions#Threshold]], [[<code>&lt;ThresholdNow/&gt;</code>|Executions#ThresholdNow]], [[<code>&lt;Repeat/&gt;</code>|Executions#Repeat]], [[<code>&lt;Control/&gt;</code>|Executions#Control]], [[<code>&lt;SyntheticTurbulence/&gt;</code>|Executions#SyntheticTurbulence]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `Method=` | Optimization method | Select from: MMA L-BFGS-B |
| `Material=` | Optional constraint on "amount of material", which is the sum of Topological parameters | Select from: more, less |
| `XAbsTolerance=` |  | Numeric (float) |
| `RelTolerance=` | Relative Tolerance | Numeric (float) |
| `AbsTolerance=` | Absolute Tolerance | Numeric (float) |
| `StopAtValue=` | At what value of the objective to stop | Numeric (float) |
| `MaxEvaluations=` | Maximal number of evalulations (optimizer iterations) | Numeric (int) |
##  Threshold 

```xml
<Threshold .../>
```

Goes with a threshold from 0 to 1. Then for a specific threshold sets all the parameter below the threshold to 0 and above the threshold to 1. Then runs the calculation for the binary (0-1) parameter set.
 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `Levels=` | Number of Levels to calculate between 0 and 1 | Numeric (int) |
##  ThresholdNow 

```xml
<ThresholdNow .../>
```

For a specific threshold sets all the parameter below the threshold to 0 and above the threshold to 1. Then runs the calculation for the binary (0-1) parameter set.
 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `Level=` | Threshold level to apply | Numeric (float) |
##  Repeat 

```xml
<Repeat Times="5">
  <Init/>
  <Solve Iterations="1000"/>
  <VTK/>
</Repeat>
```

A loop element 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `Times=` | Numer of Times to repeat a segment | Numeric (int) |
##  Control 

```xml
<Control Iterations="1s">
  <CSV file="example/sin.csv" Time="x*1s">
    <Params PY="Sin*0.5m+1m"/>
    <Params PR="Cos*2+1"/>
  </CSV>
</Control>
```

Element prescribing time-dependent Settings 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
##  SyntheticTurbulence 

```xml
<SyntheticTurbulence .../>
```

Prescribe properties of the synthetic turbulence generated for initialization and boundary conditions 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `Modes=` | Number of harmonic modes to generate for the turbulence | Numeric (int) |
| `Spread=` | The way to divide the spectrum to a finite number of modes | Select from: Even, Log, Quantile |
| `Spectrum=` | Type of spectrum to use | Select from: Von Karman, One Wave |
| `MainWaveLength=` | Main wave-length in the Von Karman spectrum | Value with unit (float) |
| `DiffusionWaveLength=` | Diffusion scale wave-length in the Von Karman spectrum | Value with unit (float) |
| `MinWaveLength=` | Minimal space wave-length | Value with unit (float) |
| `MaxWaveLength=` | Maximal space wave-length | Value with unit (float) |
| `TimeWaveLength=` | Time wave-length of the syntetic turbulence (can be also `TimeWaveNumber` or `TimeWaveFrequency`) | Value with unit (float) |
