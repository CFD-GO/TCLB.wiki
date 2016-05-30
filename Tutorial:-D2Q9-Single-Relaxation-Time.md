This tutorial will try to teach you how to make and use lattice Boltzmann (LB) models within the TCLB environment. First a brief overview will be given of the discrete [lattice Boltzmann equation](https://en.wikipedia.org/wiki/Lattice_Boltzmann_methods) taking advantage of the Bhatnagar-Gross-Krook (BGK) collision operator (also known as single relaxation time operator) will be given, then the code required to simulate Poiseuille flow will be developed.

## The BGK-lattice Boltzmann Equation:
The discrete form of the Boltzmann transport equation can be expressed as:

[[http://mathurl.com/hexzdra.png]]

This describes the evolution of particle distribution functions along discrete velocities, where the right hand side is often referred to as the collision operation and the evaluation to the left hand side, the streaming operation. Note here that we are going to work in lattice units during the description of the model in which we assume ![\Delta x = \Delta t = 1](https://latex.codecogs.com/gif.latex?\\Delta&space;x=\\Delta&space;t=1). For the D2Q9 model, this assumption allows us to express the 9 discrete directions as,

[[http://mathurl.com/jrwokct.png]]

Additionally, we define the equilibrium distribution function found by an expansion of a Maxwellian distribution as,

[[http://mathurl.com/h7levho.png]]

where,

[[http://mathurl.com/hy2z63k.png]]

[[http://mathurl.com/hzh55qb.png]]

### Boundary Conditions and Force Implementation
For this specific example, we are looking at flow through a channel. We can utilise periodic conditions along the x-axis but have to implement no-slip wall conditions to limit the y-domain. To do this with LBM, the bounceback method is used. In this, particle distribution functions that stream into a node flagged as a "wall" are reversed, or "bounced-back" in the direction they came. Therefore, in general for a D2Q9 lattice we obtain,

[[http://mathurl.com/hlf6fru.png]]

where the ' indicates the post-bounce-back direction.

To drive the fluid in the Poiseuille flow example, a body force will be applied. For this we consider a body force **G** acting in each time increment resulting in a momentum change of ![\Delta (\rho u = G](https://latex.codecogs.com/gif.latex?\\Delta&space;[\\rho&space;u]=G). To incorporate this, we modify the equilibrium velocity,

[[http://mathurl.com/hs9z8qp.png]]

This approach ultimately acts to relax each particle distribution function towards an equilibrium momentum that has included the time-incremental change due to the applied body force. To obtain the bulk fluid velocity, the before and after collision momentum is averaged giving,

[[http://mathurl.com/hne9nsh.png]]

and with this we now have all we the dynamics required to implement the specified example.

## Model Creation in TCLB
As per the [FD wave equation tutorial](https://github.com/CFD-GO/TCLB/wiki/Tutorial---FD-Wave-equation), we want to set up a folder named d2q9_SRT in the _/src_ folder within TCLB. Additionally, the generic file structure needs to be created consisting of _conf.mk, Dynamics.c, Dynamics.R_. 

To start off the model, we look to add the nine distribution functions for the nine discrete velocities. This is implemented in the _Dynamics.R_ file, but instead of adding each as its own field we look to stream the functions in the process of calling them at each node. To do this we instead add them as [Densities](https://github.com/CFD-GO/TCLB/wiki/Fields#Densities):
```R
AddDensity(name="f[0]"), dx=0, dy=0)
AddDensity(name="f[1]"), dx=1, dy=0)
AddDensity(name="f[2]"), dx=0, dy=1)
AddDensity(name="f[3]"), dx=-1, dy=0)
AddDensity(name="f[4]"), dx=0, dy=-1)
AddDensity(name="f[5]"), dx=1, dy=1)
AddDensity(name="f[6]"), dx=-1, dy=1)
AddDensity(name="f[7]"), dx=-1, dy=-1)
AddDensity(name="f[8]"), dx=1, dy=-1)
```
Here it can be noted that the dx and dy coordinates correspond with the **c** matrix previously given. At this stage, it helps to assess what other values we will need to define to initialise and run the LBM. To start off the method, a fluid density and initial velocities need to be given, then to perform the collision operation the relaxation time needs to be defined as well as the magnitude of the applied body force. Additionally, from this simulation we want to be able to interrogate the macroscopic fluid velocity and density (so these must be added as [Quantities](https://github.com/CFD-GO/TCLB/wiki/Quantities) for output)  For this, we define in _Dynamics.R_:
```R
AddQuantity( name="U",unit="m/s", vector=TRUE )
AddQuantity( name="Rho",unit="kg/m3" )

AddSetting( name="omega", comment='inverse of relaxation time')
AddSetting( name="nu", omega='1.0/(3*nu+0.5)', default=0.16666666, comment='viscosity')
AddSetting( name="Velocity",default=0, comment='inlet/outlet/init velocity', zonal=TRUE)
AddSetting( name="GravitationX",default=0, comment='body/external acceleration', zonal=TRUE)
AddSetting( name="GravitationY",default=0, comment='body/external acceleration', zonal=TRUE)
AddSetting( name="Density",default=1, comment='Density')
```
From the above, we have all the variables we need to implement the LBM. The first step is to initialise the lattice over the required domain, this is incorporated as part of the dynamics that are occurring in the model and must be incorporated into the _Dynamics.c_ file within the **Init()** function.
```c
CudaDeviceFunction void Init(){
    real_t u[2] = {Velocity, 0.0};
    real_t d = Density;
    SetEquilibrium(d,u);
}
```
It can be noted here that we are calling on the function _SetEquilibrium()_ within which we want to calculate the equilibrium distribution ![f_i^{eq}](https://latex.codecogs.com/gif.latex?f_i^{eq}) for the given density and velocity fields.
```c
CudaDeviceFunction void SetEquilibrium(real_t d, real_t u[2])
{
f[0] = ( 2. + ( -u[1]*u[1] - u[0]*u[0] )*3. )*d*2./9.;
f[1] = ( 2. + ( -u[1]*u[1] + ( 1 + u[0] )*u[0]*2. )*3. )*d/18.;
f[2] = ( 2. + ( -u[0]*u[0] + ( 1 + u[1] )*u[1]*2. )*3. )*d/18.;
f[3] = ( 2. + ( -u[1]*u[1] + ( -1 + u[0] )*u[0]*2. )*3. )*d/18.;
f[4] = ( 2. + ( -u[0]*u[0] + ( -1 + u[1] )*u[1]*2. )*3. )*d/18.;
f[5] = ( 1. + ( ( 1 + u[1] )*u[1] + ( 1 + u[0] + u[1]*3. )*u[0] )*3. )*d/36.;
f[6] = ( 1. + ( ( 1 + u[1] )*u[1] + ( -1 + u[0] - u[1]*3. )*u[0] )*3. )*d/36.;
f[7] = ( 1. + ( ( -1 + u[1] )*u[1] + ( -1 + u[0] + u[1]*3. )*u[0] )*3. )*d/36.;
f[8] = ( 1. + ( ( -1 + u[1] )*u[1] + ( 1 + u[0] - u[1]*3. )*u[0] )*3. )*d/36.;
}
```
With the equilibrium function taken care of, we can now look at updating our initialised lattice. For this, the streaming operation is taken care of with the specification of [Densities](https://github.com/CFD-GO/TCLB/wiki/Fields#Densities) that we made. The collision operation however needs to be implemented and bounce-back for nodes flagged as walls. To do this, we define the _run()_ function to describe what happens at each node at each timestep.
```c
CudaDeviceFunction void Run() {
// This defines the dynamics that we run at each node in the domain.
    switch (NodeType & NODE_BOUNDARY) {
	case NODE_Solid:
	case NODE_Wall:
		BounceBack();
		break;
    }
	if (NodeType & NODE_BGK) 
	{
		CollisionBGK();
	}
}
```
The switch function described can also be used for the implementation of velocity/pressure boundaries, but these will not be discussed in this tutorial. As can be seen above, we need to define functions that describe both the _BounceBack()_ and _CollisionBGK()_ operations. The bounce-back operation occurs as described in the theory component of this tutorial where distribution functions are reversed:
```c
CudaDeviceFunction void BounceBack() {
// Method to reverse distribution functions along the bounding nodes.
     	real_t uf;
	uf = f[3];
	f[3] = f[1];
	f[1] = uf;
	uf = f[4];
	f[4] = f[2];
	f[2] = uf;
	uf = f[7];
	f[7] = f[5];
	f[5] = uf;
	uf = f[8];
	f[8] = f[6];
	f[6] = uf;
}
```
While the BGK collision involved implementing the left hand side of the discrete Boltzmann equation:
```c
CudaDeviceFunction void CollisionBGK() {
// Here we perform a single relaxation time collision operation.
// We save memory here by using a single dummy variable
	real_t u[2], d, f_temp[9];
	d = getRho();
	// pu* = pu + rG
	u[0] = (( f[8]-f[7]-f[6]+f[5]-f[3]+f[1] )/d + GravitationX/omega );
	u[1] = ((-f[8]-f[7]+f[6]+f[5]-f[4]+f[2] )/d + GravitationY/omega );
	f_temp[0] = f[0];
	f_temp[1] = f[1];
	f_temp[2] = f[2];
	f_temp[3] = f[3];
	f_temp[4] = f[4];
	f_temp[5] = f[5];
	f_temp[6] = f[6];
	f_temp[7] = f[7];
	f_temp[8] = f[8];
	SetEquilibrium(d, u); //stores equilibrium distribution in f[0]-f[8]
	f[0] = f_temp[0] - omega*(f_temp[0]-f[0]);	
	f[1] = f_temp[1] - omega*(f_temp[1]-f[1]);
	f[2] = f_temp[2] - omega*(f_temp[2]-f[2]);
	f[3] = f_temp[3] - omega*(f_temp[3]-f[3]);	
	f[4] = f_temp[4] - omega*(f_temp[4]-f[4]);
	f[5] = f_temp[5] - omega*(f_temp[5]-f[5]);
	f[6] = f_temp[6] - omega*(f_temp[6]-f[6]);	
	f[7] = f_temp[7] - omega*(f_temp[7]-f[7]);
	f[8] = f_temp[8] - omega*(f_temp[8]-f[8]);
}
```
With all the dynamics described for each node, all that is left to do now is calculate the macroscopic variables using **Get** functions to correspond with the Quantities stated in _Dynamics.R_. For this, we note that the macroscopic density is the sum of all the distribution functions and the momentum is the sum of the distribution functions multiplied by the discrete velocity directions.
```c
CudaDeviceFunction real_t getRho() {
// This function defines the macroscopic density at the current node.
	return f[8]+f[7]+f[6]+f[5]+f[4]+f[3]+f[2]+f[1]+f[0];
}

CudaDeviceFunction vector_t getU() {
// This function defines the macroscopic velocity at the current node.
	real_t d = f[8]+f[7]+f[6]+f[5]+f[4]+f[3]+f[2]+f[1]+f[0];
	vector_t u;
	// pv = pu + G/2
	u.x = (( f[8]-f[7]-f[6]+f[5]-f[3]+f[1] )/d + GravitationX*0.5 );
	u.y = ((-f[8]-f[7]+f[6]+f[5]-f[4]+f[2] )/d + GravitationY*0.5 );
	u.z = 0;
	return u;
}
```

##Setting up a Simulation
So that we can validate this example, we want to give the relation between physical and lattice units. For this, we need to describe how the spacial and time dimensions relate. The most natural way for this is to give the physical 'dx' size and the actual fluid viscosity. This information is stored at the start of the _xml_ input file under the parent heading of <Units>, for this you want to first create a new file by the name of D2Q9_Poiseuille.xml:
```xml
<?xml version="1.0"?>
<CLBConfig version="2.0" output="output/">
	<Units>
		<Params size="0.0005m" gauge="1"/>
		<Params nu="1e-5m2/s" gauge="0.1666666666"/>
	</Units>
```
The reason for this, is it gives not only a view of how to implement physical values in TCLB but gives a straight forward method to calculate the expected maximum physical velocity analytically. For ease, we do this through a comparison of the maximum velocity which in Poiseuille is given by:

[[http://mathurl.com/zjq68e8.png]]

The setup of the test simulation domain is arbitrary and different values can be tested from those shown here. A channel of _0.02m_ length and _0.0095m_ height is chosen with an applied body force of _0.000311634m/s^2_. As stated above one lattice spacing is equal to 0.0005m so the total size of the simulation domain will be _0.02 x (0.0095+2*0.0005) m_. This is defined as the geometry of the system in the xml set up file noting that the in-built Channel function is used to specify the bottom and top nodes as walls:
```xml
<Geometry nx="0.02m" ny="0.0105m">
	<BGK><Box/></BGK>
	<Wall mask="ALL">
		<Channel/>
	</Wall>
</Geometry>
```
Here we can see that the collision method specified for the cells in the entire domain is BGK to align with the _Run_ function. Following on from the geometry of the domain, the model specific settings (defined in _Dynamics.R_) need to be defined. For this we take a fluid of density _1000kg/m^3_ and choose a relaxation time of the value 1.
```xml
<Model>
	<Params Velocity="0.0"/>
	<Params omega="1.0"/>
	<Params GravitationX="0.000311634m/s2"/>
	<Params Density="1000kg/m3"/>
</Model>
```
The final step is to output the fluid domain both at the start (so we can be sure that we have initialised the lattice correctly) and after the final solution step.
```xml
	<VTK/>
	<VTK Iterations="50000"/>
	<Solve Iterations="50000"/>
</CLBConfig>
```
With the model and set-up files created, we can now look to make and run d2q9_SRT. To do this first enter the TCLB directory and call the run file along with the input file location, after this, the analysis can be performed in Paraview:
```bash
make d2q9_SRT
CLB/d2q9_SRT/main example/D2Q9_Poiseuille
paraview output/D2Q9_Poiseuille_VTK_P00_..pvti
```
To run in parallel an mpi run can also be initiated:
```bash
mpirun -np 8 CLB/d2q9_SRT/main example/D2Q9_Poiseuille
```
Inspecting the result at the final timestep it can be seen that the flow has developed to (to eliminate step-wise appearance the filter Cell Data to Point Data can be used):

[[https://github.com/TravisMitchell/TCLB/blob/develop/figures/d2q9_SRT_verification.png]]

From the analytical equation given before, we expect a maximum velocity of _0.000351562m/s_, while in the results it is found to be _0.00035293m/s_ showing an error of 0.389%.

