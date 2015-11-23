#  Optimization and Optimal Control 
##  OptimalControl 

 

| Attribute | Comment | Value |
| --- | --- | --- |
| `what=` | Select a time-dependent setting to optimize | Select from: SettingInZone |
##  OptimalControlSecond 

Parametrises a time-dependend Setting with the value of every second iteration. Values inbetween are interpolated.
 
### Example
```xml
<OptimalControlSecond what="Velocity-inlet" lower="0.0" upper="0.05"/>
```


| Attribute | Comment | Value |
| --- | --- | --- |
| `what=` | Select a time-dependent setting to optimize | Select from: SettingInZone |
| `lower=` | Lower limit on the value of the Setting | Value with unit (float) |
| `upper=` | Upper limit on the value of the Setting | Value with unit (float) |
##  Fourier 

Makes a truncated Fourier transform of a time-dependent Setting (OptimalControl)
 
### Example
```xml
<Fourier>
  <OptimalControlSecond what="Velocity-inlet"/>
</Fourier>
```


| Attribute | Comment | Value |
| --- | --- | --- |
| `what=` | Select a time-dependent setting to optimize | Select from: SettingInZone |
