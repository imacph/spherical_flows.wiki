Welcome to the spherical_flows wiki!

This code calculates the time-periodic linear response of a homogeneous and rapidly rotating Newtonian fluid enclosed within a sphere or spherical shell container. 

Consider a sphere/spherical shell with outer radius $R$ and inner radius $r$ (for a sphere $r = 0$).  The volume of the sphere is filled with an incompressible fluid of uniform density and temperature rotating with angular velocity $\Omega_0$ about a fixed axis $\hat{e}_z$.  The rotation axis defines the pole of the spherical-polar coordinate system $(r,\theta,\varphi)$ where $r$ is the radius, and $\theta$ and $\varphi$ are colatitude and longitude, respectively.  

The equations of motion in the rotating reference frame are given by,

$$\frac{d\vec{u}}{dt} + \vec{u} \cdot \nabla \vec{u} + 2 \Omega_0 \hat{e}_z \times \vec{u} = -\frac{1}{\rho}\nabla P + \nu \nabla^2 \vec{u}$$
$$ \nabla \cdot \vec{u} = 0$$

Where $\nu$ is the kinematic viscosity and $P$ is the reduced pressure, which includes the centrifugal force, the depth of the spherical shell is defined by $d = R-r$, which is used as the non-dimensional length scale within the numerical calculations.  It is natural to define the Ekman number, which is a non-dimensional parameter controlling the strength of the Coriolis force relative to viscosity. It is given by

$$E = \frac{\nu}{\Omega_0 d^2}$$

Using the rotational timescale $\Omega_0^{-1}$, the momentum equation can be written in terms of non-dimensional variables as,


$$\frac{d\vec{u}}{dt} + \vec{u} \cdot \nabla \vec{u} + 2 \hat{e}_z \times \vec{u} = -\nabla P + E \nabla^2 \vec{u}$$.

We neglect the non-linear term as quadratic in the small velocity field for weak forcing.  Furthermore, we restrict our attention to solutions with harmonic periodicity in time.  So we consider a fixed forcing/response frequency $\lambda$ and parametrize the velocity field as follows,

$$\vec{u} = \frac{1}{2} \vec{q}e^{i \lambda t}+\text{c.c.}$$,

where $\vec{q}$ is a complex-valued field that depends only on spatial variables.  