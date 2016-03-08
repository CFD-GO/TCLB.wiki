This tutorial will try to teach you how to make and use a new model in TCLB. First it will discuss our goal: the model we want to create. Then it will take you step by step, on how to create all the needed components.

## Finite Difference Wave equation
We want to discretize the [Wave Equation](https://en.wikipedia.org/wiki/Wave_equation):
```latex
u'' = k^2\Delta u
```
For this purpose we will use Finite Difference method. First we change the equation into two first order (in time) equations:
```latex
v' = k^2\Delta u
v' = u
```

Now let us discretise the [Laplace operator](https://en.wikipedia.org/wiki/Laplace_operator) with simple finite difference (in 2D):
```latex
\Delta u \simeq \frac{u_{i-1,j}+u_{i+1,j}+u_{i,j-1}+u_{i,j+1}-4 u_{i,j}}{dx^2}
```

Finnaly we will use, what is called [Semi-implicit Euler rule](https://en.wikipedia.org/wiki/Semi-implicit_Euler_method) to integrate this equation in time. This will give us:
```latex
v^{n+1}_{i,j} = v^n_{i,j} + dt * k^2 \Delta u
u^{n+1}_{i,j} = u^n_{i,j} + dt * v^{n+1}_{i,j}
```
The semi-implicit-ness can be seen in the index of `v` in the second line

Finnaly: we will get rid of all units by assuming `dx` and `dt` equal to 1

# Implementation
## Creating a model
Every model in TCLB is defined by a subdirectory of `src`. Let us now create a new one:
```bash
mkdir src/wave
touch src/wave/conf.mk
```
The `conf.mk` file stores some additional settings for a model, but it also tells TCLB that this directory is in fact a model.

Now we have to add two main files defining everything: `Dynamics.R` - defining all the setup of the model, and `Dynamics.c` - defining what will be happening in a node.

We want to have two [[Fields]]: `u` and `v`. So we define them in `Dynamics.R`:
```R
AddField(name="u")
AddField(name="v")
```

Then we need the main dynamics of a node. First let us create a model that doesn't do anything:
```c
CudaDeviceFunction float2 Color() {
  float2 ret;
  ret.x = 0;
  ret.y = 1;
  return ret;
}

CudaDeviceFunction void Init() { }

CudaDeviceFunction void Run() { }
```

The `CudaDeviceFunction` prefix is needed for all functions in `Dynamics.c` for technical reasons. As you can see we needed to fill only the `Color` function, as it is the only one which returns a value. For now, the model doesn't make sense. Let us first understand what these function do:

Function | Description
--- | ---
`Init` | This function is called in all the nodes at the beginning of the simulation. All the initialization have to happen here
`Run` | This function will be called in every node in every iteration - it is the main dynamic of a node
`Color` | This function is useful only for the version of CLB with enabled graphics. It calculates the level `x` on which the color of a pixel will be based. In most cases this will be temperature or velocity.

## First dynamics

First, we want to initialize our fields:
```c
CudaDeviceFunction void Init() {
  u = 0;
  v = 0;
}
```

Then let us start with a model that just preserves both fields without changing them. In TCLB we access fields with a notation `u(dx,dy)`, where `dx` and `dy` is the position from which to take the field, relative to the current node:
```c
CudaDeviceFunction void Run() {
  u = u(0,0);
  v = v(0,0);
}
```

## Adding [[Quantities]]
Finally we want to access the resulting data. In TCLB, the data that will be exported to VTK, TXT or other format, are called [[Quantities]]. Let us add a quantity `U` to `Dynamics.R`:
```R
AddQuantity(name="U")
```
Now we have to add the calculation:
```c
CudaDeviceFunction real_t get() {
  return u(0,0);
}
```

