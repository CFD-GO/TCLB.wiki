### Swirl using external circular force field

**model needs to support BC[0] and BC[1] density and use them as gravitational field**
```R
AddDensity("BC[0]", dx=0,dy=0, group="BC")
AddDensity("BC[1]", dx=0,dy=0, group="BC")
```


```xml
<?xml version="1.0"?>
<CLBConfig version="2.0">
        <Geometry ny="256" nx="256" predef="none" model="MRT">
		<MRT><Box/></MRT>
		<Wall  mask="ALL" >
            <Box ny="1"/>
        	<Box dy="-1"/>
<Box ny="1"/>
<Box dy="-1"/>
        </Wall>
        
 <!--       <EPressure name="outlet">
			<Box dx="1"/>
        </EPressure>
        <WPressure name="inlet">
			<Box dx="-1"/>
        </WPressure>
-->


	</Geometry>
	<Model>
		<Params nu="0.16666666666"/>
        <Params 
            Density-inlet="1.00000"
            Density-outlet="1."
            />
    </Model>
    <!--
     module.py must be in pythonpath
     the "." is added to pythonpath automaticly
     PYTHONPATH=$PYTHONPATH:./example mpirun -np 2 ./CLB/d2q9/main example/runexternal.xml 
    -->
    <CallPython module="runexternal" function="test" pass_component="BC[0],BC[1]"/>
	<Solve Iterations="1000" output="output/">
        <VTK Iterations="100"/>
    </Solve>


</CLBConfig>

```


```python
from mpi4py import MPI
import numpy as np
import matplotlib.pyplot as plt
def test(*args):
    comm = MPI.COMM_WORLD
    rank = comm.Get_rank()



    Fx = np.asarray(args[1])
    shape = Fx.shape
    Fy = np.asarray(args[2]).reshape((shape[1],shape[0],1))
    Fx = Fx.reshape((shape[1],shape[0],1))
    
    
    X = np.zeros_like(Fx)
    Y = np.zeros_like(Fy)
    
    for x in range(shape[0]):
        X[:,x] = x

    for y in range(shape[1]):
        Y[y,:] = y
  
    L = float(np.max(X))
    X = X / L - 0.5
    Y = Y / L
    Y = Y - 0.5 * np.max(Y)
    
    R = np.sqrt(X**2 + Y**2)
    Theta = np.arctan2(Y,X)
    c1 = 60
    c2 = 0.0001

    Fy[:,:] = np.cos(Theta) * np.exp(-c1*R**2) * c2
    
    Fx[:,:] = -np.sin(Theta) * np.exp(-c1*R**2) * c2

    
    plt.contourf(X[:,:,0],Y[:,:,0],Theta[:,:,0])
    plt.quiver(X[:,:,0],Y[:,:,0],Fx[:,:,0],Fy[:,:,0])
    plt.show()



if __name__ == "__main__":
    test(0,np.zeros([20,10,1]),np.zeros([20,10,1]))
```