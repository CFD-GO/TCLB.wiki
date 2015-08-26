Settings are variables that can be set in the [[xml case files|Case files]] and accessed by [[dynamics|Dynamics.c]] in all the nodes.

Settings can be [[zonal|Settings#Zonal]], which means that they are specific for a [[zone|Geometry]] in the mesh. All other settings are global for the mesh.

Setting can be defined in [[Dynamics.R]] with:
``` R
AddSetting(name="Name", comment="some comment")
```

### Zonal
