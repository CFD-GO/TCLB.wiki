Quantities are values that can be exported to VTK files (and [[Catalyst]]). In most cases they are macroscopic human-readable quantites like velocity, pressure, displacement etc.

You can define Quantities in [[Dynamics.R]] with:
``` R
AddQuantity(name="Name", unit="unit", comment="Some comment")
```
