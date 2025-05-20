The PDE hydrodynamics problem is ultimately represented with a $\ell_{\text{max}} \times \ell_{\text{max}}$ block matrix comprised of $N\times N$ sub-matrices, each corresponding to the radial discretization of the equations for a single potential function coefficient with $N$ gridpoints/spectral functions.   

```python
class Matrix_builder(self,n_rad_max,rad_ratio,m,l_max,
                    radial_endpoint_inclusive=True,
                    stress_free_icb=False,stress_free_cmb=False,
                    radial_method="chebyshev",radial_grid=None)
```