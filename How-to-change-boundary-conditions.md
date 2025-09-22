## Tutorial 2: changing boundary conditions 

We suppose [Tutorial 1](How-to-change-initial-conditions) has already been solved. Then, let us continue using the directory `/sample/adiabatic_spheroid`, which was made at the beginning of [Tutorial 1](How-to-change-initial-conditions). 

### Preliminary

Let us slightly change the function `void Fmv::set_Psi_spheroid(double mu,double kk,double xi2)` as follows \
<img width="1488" height="255" alt="image" src="https://github.com/user-attachments/assets/90033660-1ca5-49bb-b59c-7f752a357d7a" /> \
Namely, 

$$
\zeta=-2\ln \Psi=-\mu\left\[\exp\left(-\frac{1}{6}k^2 \left((X-q)^2+Y^2+Z^2\right)\right)\right\]W(R). 
$$

We note that this configuration is *NOT* compatible with the default settings of the boundary conditions. \
To make it compatible with boundary conditions, we employ the reflection boundary condition also for the $x$-direction: \
<img width="518" height="419" alt="image" src="https://github.com/user-attachments/assets/332f9802-8560-4bc5-80d8-a264b4bc749b" />


## How to edit files

### Editting `/adiabatic_spheroid/cosmos_boundary.cpp`

- To be written...

## How to run

- You may create `/adiabatic_spheroid` directory at the top of COSMOS directory by doing the command as \
  `./makecosmos.sh adiabatic_spheroid`. \
  If the `/adiabatic_spheroid` directory is created successfully at the top of COSMOS directory, you are ready to compile and run.

- The last step is to move to the `/adiabatic_spheroid` directory as `cd adiabatic_spheroid`, do `make` there, and run the executable output as `./cosmos`.


