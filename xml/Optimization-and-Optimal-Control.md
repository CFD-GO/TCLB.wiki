#  Optimization and Optimal Control 
##  OptimalControl 

```xml
<OptimalControl .../>
```

 

| Attribute | Comment | Value |
| --- | --- | --- |
| `what=` | Select a time-dependent setting to optimize | Select from: SettingInZone |
##  OptimalControlSecond 

```xml
<OptimalControlSecond what="Velocity-inlet" lower="0.0" upper="0.05"/>
```

Parametrises a time-dependend Setting with the value of every second iteration. Values inbetween are interpolated.
 

| Attribute | Comment | Value |
| --- | --- | --- |
| `what=` | Select a time-dependent setting to optimize | Select from: SettingInZone |
| `lower=` | Lower limit on the value of the Setting | Value with unit (float) |
| `upper=` | Upper limit on the value of the Setting | Value with unit (float) |
##  Fourier 

```xml
<Fourier>
  <OptimalControlSecond what="Velocity-inlet"/>
</Fourier>
```

Makes a truncated Fourier transform of a time-dependent Setting (OptimalControl)
 

| Attribute | Comment | Value |
| --- | --- | --- |
| `modes=` | Number of Fourier modes to use for the parametrization | Select from: int |
| `lower=` | Lower limit on the Fourier coefficients | Value with unit (float) |
| `upper=` | Upper limit on the Fourier coefficients | Value with unit (float) |
