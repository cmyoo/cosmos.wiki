## Tutorial 2: changing boundary conditions 

We suppose [Tutorial 1](How-to-change-initial-conditions) has already been solved. Then, let us start by creating a new directory `/sample/shifted_peak` by copying the directory `/sample/adiabatic_spheroid`, which was made at the beginning of [Tutorial 1](How-to-change-initial-conditions). 

### Preliminary

Let us slightly change the function `void Fmv::set_Psi_spheroid(double mu,double kk,double xi2)` as follows \
<img width="1488" height="255" alt="image" src="https://github.com/user-attachments/assets/90033660-1ca5-49bb-b59c-7f752a357d7a" /> \
Namely, 

$$
\zeta=-2\ln \Psi=-\mu\left\[\exp\left(-\frac{1}{6}k^2 \left((X-q)^2+Y^2+Z^2\right)\right)\right\]W(R). 
$$

We note that this configuration is *NOT* compatible with the default settings of the boundary conditions. 



## How to edit files

### Creating a working directory

- Copy the directory `/sample/adiabatic_spherical` to `/sample/adiabatic_spheroid`

### Editting `/adiabatic_spheroid/cosmos.cpp`

- Introduce the initial data setting function `fmv->initial_spheroid(mu,kk,xi2)`, where we reuse the parameter `xi2` as the parameter $q$. The function is newly defined in `cosmos_initial.cpp` and listed in `cosmos.h`. \
  <img width="437" height="410" alt="image" src="https://github.com/user-attachments/assets/aafdac0b-1113-4970-95a2-29c56c274063" />

### Editting `/source/cosmos.h` $\rightarrow$ `/sample/adiabatic_spheroid/cosmos.h`

- Add the declaration of the function `void initial_spheroid(double mu,double k,double xi2)` and `void set_Psi_spheroid(double mu,double k,double xi2)`. \
  <img width="500" height="388" alt="image" src="https://github.com/user-attachments/assets/dbc8df60-ea3d-4d83-904f-5bb86f932659" />

### Editting `/source/cosmos_initial.cpp` $\rightarrow$ `/sample/adiabatic_spheroid/cosmos_initial.cpp`

- Add the definition of `void Fmv::initial_spheroid(double mu,double k,double xi2)`. \
  <img width="532" height="251" alt="image" src="https://github.com/user-attachments/assets/290be4fa-7bf2-4beb-a103-69be17e2ed5c" />

- Add the definition of `void Fmv::set_Psi_spheroid(double mu,double kk,double xi2)`. \
  <img width="845" height="1027" alt="image" src="https://github.com/user-attachments/assets/1d1ff933-309c-4417-8dd5-705c21ce4407" />


### Editting `/adiabatic_spheroid/par_ini.d`

- Set the parameter value for continue to "0". 
- Change the value of the parameter `xi2` to, e.g., "0.8". \
  <img width="443" height="181" alt="image" src="https://github.com/user-attachments/assets/71fb2d77-6a73-4686-b0cb-34612965f790" /> \
- Change the maximum step of the main loop if necessary. 

## How to run

- You may create `/adiabatic_spheroid` directory at the top of COSMOS directory by doing the command as \
  `./makecosmos.sh adiabatic_spheroid`. \
  If the `/adiabatic_spheroid` directory is created successfully at the top of COSMOS directory, you are ready to compile and run.

- The last step is to move to the `/adiabatic_spheroid` directory as `cd adiabatic_spheroid`, do `make` there, and run the executable output as `./cosmos`.


