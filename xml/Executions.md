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

 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]), [[Executions]] ([[<code>&lt;Solve/&gt;</code>|Executions#Solve]], [[<code>&lt;Adjoint/&gt;</code>|Executions#Adjoint]], [[<code>&lt;Optimize/&gt;</code>|Executions#Optimize]]) 


| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
##  Optimize 

```xml
<Optimize .../>
```

 
Possible children: [[Params]] ([[<code>&lt;Params/&gt;</code>|Params#Params]]), [[Executions]] ([[<code>&lt;Solve/&gt;</code>|Executions#Solve]], [[<code>&lt;Adjoint/&gt;</code>|Executions#Adjoint]], [[<code>&lt;Optimize/&gt;</code>|Executions#Optimize]]) 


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
