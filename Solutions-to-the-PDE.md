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
mat_builder = instance of Matrix_builder class used to create the PDE matrix from which soln is derived. 
ek = ekman number
for_freq = oscillation frequency of solution
```