The set of ODEs at the center of the numerical method can be expressed as two equations for each distinct pair of spherical harmonic degree and order $(\ell,m)$

$$\tag{A.1}{A_\ell^m Z_\ell^m = C_\ell^m W_{\ell-1}^m + D_\ell^m W_{\ell+1}^m}$$
$$\tag{A.2}{A_\ell^m B_\ell^m W_\ell^m = C_\ell^m Z_{\ell-1}^m + D_\ell^m Z_{\ell+1}^m}$$

The form of this set of equations suggests a natural ordering of the coefficient functions in solution vectors for each spherical harmonic order $m$, one which only gives rise to a pair of block matrix systems with only nearest neighbor coupling 

$$\begin{bmatrix}
A_1^m & - D_1^m & 0 & 0 & 0 & 0 \\
-C_2^m & A_2^m B_2^m&-D_2^m &0 & 0 & 0 \\
0 & -C_3^m & A_3^m &-D_3^m &0 & 0 \\
\vdots & \ddots&\ddots & \ddots& \vdots & \vdots
\end{bmatrix} \begin{bmatrix}
Z_1^m \\ W_2^m \\ Z_3^m \\ \dots 
\end{bmatrix}^T=\text{R.H.S.}
$$

$$\begin{bmatrix}
A_1^m B_1^m & - D_1^m & 0 & 0 & 0 & 0 \\
-C_2^m & A_2^m &-D_2^m &0 & 0 & 0 \\
0 & -C_3^m & A_3^m B_3^m &-D_3^m &0 & 0 \\
\vdots & \ddots&\ddots & \ddots& \vdots & \vdots
\end{bmatrix} \begin{bmatrix}
W_1^m \\ Z_2^m \\ W_3^m \\ \dots 
\end{bmatrix}^T=\text{R.H.S.}
$$

The two sets of coefficients represent symmetry classes about the equatorial plane.  For example with the axisymmetric field $m = 0$, the set of coefficients $[Z_1^0,W_2^0,Z_3^0,\dots]$ is the equatorially symmetric part of the field, while $[W_1^0,Z_2^0,W_3^0,\dots]$ is the equatorially anti-symmetric part.  One must note that the parity of the spherical harmonic degrees in each symmetry class depends on the parity of the spherical harmonic order $m$, so the reverse is true when $m = 1$. 
