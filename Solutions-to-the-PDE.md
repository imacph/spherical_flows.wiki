# Obtaining and storing solutions to the PDE

```python
class PDE_matrix_frame(matrix,matrix_builder,ek,for_freq)
```
Class that stores a matrix representation of the PDE problem. 
```
matrix = sparse matrix represenation of the PDE from Matrix_builder
matrix_builder = instance of the Matrix_builder class used to build the PDE matrix
ek = Ekman number
for_freq = oscillation frequency of solution
```

## methods to solve PDE
```python
PDE_matrix_frame.calc_LU()
```
Calculates and stores the LU decomposition of the PDE matrix.

```python
PDE_matrix_frame.solve_sys(rhs)
```
Performs the Gaussian Elimination to obtain a solution to the linear system for a given right-hand side (rhs) vector.  The solution is stored in a new instance of the class `PDE_solution`.
```
rhs = vector representing the boundary conditions from Boundary_rhs_builder
```

# Manipulating solutions to the PDE

```python
class PDE_solution(soln,mat_builder,ek,for_freq)
```
Calculates and stores the velocity field and its gradients from the potential coefficient solution vector. 
```
soln = solution vector from linear system 
mat_builder = instance of Matrix_builder class used to create the PDE matrix from which soln is derived
ek = ekman number
for_freq = oscillation frequency of solution
```
***
```python
class Spatial_representation(theta_grid,PDE_soln)
```
Class to deal with the representation of the solution on a specific set of colatitude grid points instead of the spectral spherical harmonic method. 
```
theta_grid = set of colatitude grid points
PDE_soln = instance of PDE_solution class
```

## methods on the PDE solution
```python
PDE_solution.process_soln(odd_flag)
```
Calculates the toroidal and poloidal fields and their radial derivatives from the crude solution vector.
```
odd_flag in ['tor','pol']
```
Selects which potential field is represented in odd spherical harmonic degrees, the other will be represented in even spherical harmonic degrees ([symmetry classes of coefficient functions](https://github.com/imacph/spherical_flows/wiki/Symmetry-classes-of-the-coefficient-functions)).

***
```python
Spatial_representation.gen_theta_matrices()
```
Generates matrices that can be used to evaluate the colatitudinal derivatives of the solutions using spherical harmonic recurrence relations. 
```python
Spatial_representation.calc_vel_field()
```
Calculates the components of the velocity field on the set of colatitudinal grid-points.

```python
Spatial_representation.calc_vel_grad()
```
Calculates the components of the gradient of the velocity field, $\nabla \vec{u}$, which is a second rank tensor field, on the set of colatitudinal grid-points.

```python
Spatial_representation.calc_bulk_dissipation()
```
Calculates the components of the bulk dissipation, which is a scalar field given by $E\nabla_i u_j (\nabla_i u_j + \nabla_j u_i) = E\nabla \vec{u} : (\nabla \vec{u} + \nabla \vec{u}^T)$.  Calculates the quantity at each point on the grid and also performs the integration over the domain. 

```python
Spatial_representation.calc_total_kin()
```
Calculates the time-averaged kinetic energy of the velocity field.  Calculates the quantity at each point on the grid and also performs the integration over the domain. 

```python
Spatial_representation.calc_surface_power(full_calc=False)
```
Calculates the viscous power at the surfaces of the inner and outer spheres.  Enabling `full_calc` leads to the calculation of the terms necessary to reconstruct the periodic time-dependent signal, but by default, only the time average is calculated. 

```python
Spatial_representation.calc_advection()
```
Calculates the time-averaged components of the advection field $u_j \nabla_j u_i$.


