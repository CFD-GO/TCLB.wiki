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
```
