📜 This project focused on developing ML based time-integration schemes that could be applied on the 2D Rayleigh-Benard convection problem.
The main idea was to build a Fourier Neural Operator based model that would approximate 

$$
u(t+\Delta t) \simeq ML\left(u(t)\right)
$$

where $u(t)$ represent the input field (velocity, buoyancy, pressure) at a given time on the full 2D grid, and $u(t+\Delta t)$ is the output field after a given time-step $\Delta t$, chosen to be fixed for one given model.

_Here is a summary of some of the main lessons learned while trying to build such ML models ..._

1. [Learning the update rather than the solution](./01_update.md)
2. [Transformation seems to not matter, as long as it's global](./02_transform.md)
3. [Up-scaling helps more than increasing the number of Fourier layers](./03_upscaling.md)
4. [Toward an optimal number of Fourier modes](./04_modes.md)
5. [Resolution independence (to some extent) does not mean mesh independence](./05_mesh.md) 
