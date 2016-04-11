#  Callbacks 
##  VTK 

```xml
<VTK Iterations="1000" what="U,Rho"/>
```

Export VTK data 

| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `what=` | List of Quantities and Geometry Components to export. | Comma separated list of elements from: |
| `name=` | Name of the VTK file. | Unknown type |
##  TXT 

```xml
<TXT .../>
```

Export data to TXT file 

| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `name=` | Name of the TXT file. | Unknown type |
| `gzip=` | If to compress the TXT output | Select from: TRUE, FALSE |
##  Catalyst 

```xml
<Catalyst script="vis1.py" Iterations="1000"/>
```

Run Catalyst co-processor 

| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `export=` | Select if to provide the Catalyst co-processor with VTK Cell of Point Data | Select from: CellData, PointData |
| `script=` | Catalyst co-processing Python script | Unknown type |
| `preprocess=` | If active, the Python script will be modified so that the files will be placed in the output directory | Select from: TRUE, FALSE |
##  Log 

```xml
<Log .../>
```

 

| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `name=` |  | Unknown type |
##  Stop 

```xml
<Stop FluxChange="1e-5" Times="5" Iterations="100"/>
```

Allows to stop the computatation if a change of some Global is small for a longer time 

| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `Unknown=` | Limit on change of a specific Global | Numeric (float) |
| `Times=` | Numer of times the change have to be below the limit to stop the computation. | Numeric (int) |
##  Sample 

```xml
<Sample Iterations="1000" what="U,P" ><Point dx="10" dy="20"/></Sample>
```

Effecient sampling of quantities on each iteration, without need for VTK 

| Attribute | Comment | Value |
| --- | --- | --- |
| `Iterations=` |  | Value with unit (int) |
| `Iterations=` | Iteration period after which the sampled data will be written to a file | Numeric (int) |
| `what=` | List of Quantities to be sampled. By default all are sampled. | Comma separated list of elements from: |
