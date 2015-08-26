Case files are xml files that define the specific calculation (flow, etc.) case to run. They follow a simple format of:
```xml
<?xml version="1.0"?>
<CLBConfig version="2.0" output="output/">
        <Geometry nx="1024" ny="100">
                <MRT><Box/></MRT>
                <WVelocity name="Inlet"><Box nx="1"/></WVelocity>
                <EPressure><Box dx="-1"/></EPressure>
                <Wall>
                        <Box ny="1"/>
                        <Box dy="-1"/>
                </Wall>
        </Geometry>
        <Model>
                <Params Velocity-Inlet="0.01"/>
                <Params nu="0.05"/>
        </Model>
        <Solve Iterations="5000"/>
        <VTK Iterations="50"/>
        <Solve Iterations="1000"/>
</CLBConfig>
```

We start with the xml header `<?xml version="1.0"?>`. All the configuration is in the main `<CLBConfig>` element. In this element we can add the [[<code>output</code>|output]] attribute which gives prefix to all the output files of this run.

Next is the [[<code>&lt;Geometry&gt;</code>|Geometry]] element that defines all the geometry of the computational domain. Attributes `nx`, `ny` and `nz` define the extents of the domain, and the subelements of [[geometry|Geometry]] define all [[node types|Geometry#NodeType]] inside the domain. In this example we have an velocity inlet, pressure outlet, walls on top and bottom edge and MRT collision inside (see [[d2q9|Model d2q9]] Model). For details of the geometry definition see [[here|Geometry]].

Next is the `<Model>` element, which is just a container for [[Params]] elements. After `<Model>` element [[initialization|Action#Init]] occures. All the [[Params]] elements defines one or mode model [[settings|Settings]]. You can set them anywhere later, but it is important to set options that are important for initialization in (or before) `<Model>` element.

Next comes all [[actions|Action]] and [[callbacks|Callback]]. Basically actions are things to be done, like initialization, making 1000 iterations, etc. Callbacks are things that you want done every some iterations, like [[logs|Callback#Log]], [[VTK output|Callback#VTK]], etc. In this example we [[run|Action#Solve]] 5000 iterations without any output, then we run 1000 iterations with VTK output every 50 iterations.