
***
**Features described here are maintained by @mdzik, and are highly experimental.**
***

# Python integration: interactive console
There are 3 possible ways to use python with TCLB:
 * during code generation, using `<?python ?>` tag in `.Rt` files
 * as geometry element, using   `<PythonInline ... >...</PythonInline>` tag
 * during code run, as post-processor, data alteration, optimization etc. using `<CallPython ... />` tag


First one is straight forward, you need rPython package, and you use it in same manner as R in Rt. Look at [d2q9_pf_pressureEvolution](../blob/develop/src/d2q9_pf_pressureEvolution/Dynamics.c.Rt#L45)


## Geometry element

 * as far as I know, namespace is not preserved
 * keep it simple
 * look out for extra spaces
 * expected value: True for "mark"
 * x,y,z are normalized to 0-1 w.r.t zone block size

``` xml
<Geometry nx="1024" ny="100">
  <MRT><Box/></MRT>
  <WVelocity name="Inlet"><Inlet/></WVelocity>
  <EPressure name="Outlet"><Outlet/></EPressure>
  <Inlet nx='1' dx='5'><Box/></Inlet>
  <Outlet nx='1' dx='-5'><Box/></Outlet>
  <Wall mask="ALL">
  <Channel/>
  <PythonInline ny="50">
<!-- NO EXTRA WHITE CHARS HERE, PYTHON IS SENSITIVE TO THAT :)-->
<![CDATA[
import numpy
def test(*args, **kwargs):
    x,y,z = args
    return y < (numpy.sin(numpy.pi*x*2) / 2. + 0.5  )
]]>
</PythonInline>
  </Wall>
 </Geometry>
```

## Interactive console

_That one is neat :)_

```xml
 <Solve Iterations="1" />
 <CallPython
  module="CallPythonHandler"
  function="console"
  pass_component="BC[0],BC[1]"
  quantities="Rho,U"
/>
```

You need to run CLB with PYTHONPATH pointing to wherever you store TCLB_tools/Python, like 
``` bash $ PYTHONPATH="/home/mdzik/TCLB_tools/Python:." ~/TCLB/CLB/d2q9/main ./pythonme.xml ```
which will give:
```
[  ] -------------------------------------------------------------------------
[  ] -  CLB version:    v6.0-beta-529-g31f6a5f                               -
[  ] -        Model:                      d2q9                               -
[  ] -------------------------------------------------------------------------
[  ] Setting output path to: pythonme
[ 0] WARNING: No "Units" element in config file
[  ] Mesh size in config file: 512x512x1
[  ] Global lattice size: 512x512x1
[  ] Max region size: 262144. Mesh size 262144. Overhead:  0%
[  ] Local lattice size: 512x512x1
[  ] [0] Cumulative allocation of 46235712 b (46.2 MB)
[  ] Creating geom size:262144
[  ] Setting output path to: pythonme
[  ] loading geometry ...
[  ] Setting number of zones to 4
[  ] Setting VelocityX in zone  (-1) to 1E-5 (0.000010)
[  ] Setting VelocityX in zone Inlet (2) to 1E-5 (0.000010)
[  ] Initializing Lattice ...
[  ] Loading Lattice data from output/smoluchowski_a0_96_Save_P00_00600000_0.pri
[  ] Setting action Solve at 1.000000 iterations
[  ]      7.7 MLBUps      1.38 GB/s [====================]
[  ] Callback CallPython with no Iterations attribute
/home/mdzik/bin/anaconda2/lib/python2.7/site-packages/IPython/config.py:13: ShimWarning: The `IPython.config` package has been deprecated. You should import from traitlets.config instead.
  "You should import from traitlets.config instead.", ShimWarning)
/home/mdzik/bin/anaconda2/lib/python2.7/site-packages/IPython/frontend.py:21: ShimWarning: The top-level `frontend` package has been deprecated. All its subpackages have been moved to the top `IPython` level.
  "All its subpackages have been moved to the top `IPython` level.", ShimWarning)
[  ] Providing component BC[0] to buffer..
[  ] ...provided BC[0]
[  ] Providing component BC[1] to buffer..
[  ] ...provided BC[1]
[  ] Providing quantitie Rho to buffer..
[  ] ...provided Rho
[  ] Providing quantitie U to buffer..
[  ] ...provided U
WARNING: InteractiveShell.prompt_in1 is deprecated, use PromptManager.in_template
WARNING: InteractiveShell.prompt_out is deprecated, use PromptManager.out_template
Python 2.7.6 (default, Jun 22 2015, 18:01:27) 
Type "copyright", "credits" or "license" for more information.

IPython 4.1.2 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
help      -> Python's own help system.
object?   -> Details about 'object', use 'object??' for extra details.


    
                     (          
                (    )\ )   (   
        (       )\  (()/( ( )\  
 `  )   )\ )  (((_)  /(_)))((_) 
 /(/(  (()/(  )\___ (_)) ((_)_  
((_)_\  )(_))((/ __|| |   | _ ) 
| '_ \)| || | | (__ | |__ | _ \ 
| .__/  \_, |  \___||____||___/ 
|_|     |__/                        
    

    example: 
    #cph is already definied for you :)
    
    Fx = cph.getScalar(0)
    Fy = cph.getVector(1)
    X,Y = cph.getXY(0)
    
    
CLB [1]> 

```

where, for this config 
```
  cph.getScalar(0) <-> BC[0]
  cph.getScalar(1) <-> BC[1]
  cph.getScalar(1) <-> Rho
  cph.getVector(1) <-> U
```
(first goes components, than quantities).
* memory is shared, no copy
* components are written back to solver. That is the way to manipulate data (look at d2q9 velocity BC's)
* components are basically *densities* from .R file 
* `cph` is an object of the class `CallPythonHelper`, placed in TCLB_Tools. Any change in the way data is provided to handling function will be reflected in this handler. So do not use `*kwargs` and `*args` directly.

## Non-interative python call
* Remember: you need to set up `PYTHONPATH`. Lokal dir (`.`) is supposed to be added be default.
* MPI is supported, use mpi4py. Each worker is provided by grid offsets (`cph.offsets`). 
* Iteration number: `cph.time`

```xml
            <CallPython 
                Iterations="8000"
                module="withforce" 
                function="boundary" 
                pass_component="BC[0],BC[1]" 
                quantities="Rho,U"
            /> 
```

```python
# withforce.py
# imports, import CallPythonHelper etc.

def boundary(*args):


    cph = CallPythonHelper(*args)
        
        
    Fx = cph.getScalar(0)        
    
    Fy = cph.getScalar(1)
    U = cph.getVector(3)
    Rho = cph.getScalar(2)
    X,Y = cph.getXY(0)

# do something useful :)

```


