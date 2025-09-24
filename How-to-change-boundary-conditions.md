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
To make it compatible with boundary conditions, we employ the reflection boundary condition also for the $x$-direction: 
<img width="518" height="419" alt="image" src="https://github.com/user-attachments/assets/332f9802-8560-4bc5-80d8-a264b4bc749b" />


## How to edit files

### Editting `/adiabatic_spheroid/cosmos_boundary.cpp`

- List of functions needed to be modified: \
  void boundary_quarter(); \
  void boundary_d_quarter(); \
  void boundary_quarter_even(int i); \
  void boundary_prim_quarter(); \
  void boundary_quarter_excflags(); \
  void boundary_quarter_hflags(); \
  void boundary_psi_initial_quarter(); \
  void boundary_quarter_fluid(); \
  void boundary_quarter_scalar(); \
  void boundary_reflection(); \
  void boundary_d_reflection(); \
  void boundary_reflection_even(int i); \
  void boundary_prim_reflection(); \
  void boundary_reflection_hflags(); \
  void boundary_psi_initial(); \
  void boundary_reflection_fluid(); \
  void boundary_reflection_scalar(); 

- How to modify \
  Since the modification is needed only for the boundary condition across the plane of $y=0$, the lines including `kl[k]` have to be modified. 
  Since the partner of the identification changes to have the opposite sign of the $x$-coordinate, the sign of the index specifying the grid number of the $x$-direction should be flipped. 
  For vector and tensor variables, additional sign flips associated with the rotation around the $z$-axis should also be eliminated. 
  For example, the following modifications have to be made for all lines including `kl[k]`: \
  <img width="606" height="57" alt="image" src="https://github.com/user-attachments/assets/989276c1-1509-435c-9b0b-3faa63689565" /> \
  <img width="693" height="53" alt="image" src="https://github.com/user-attachments/assets/86c49c28-4749-44cb-870c-dbf0894096a6" /> \
  <img width="795" height="52" alt="image" src="https://github.com/user-attachments/assets/fad28c4b-6123-4e6f-9327-96de0d1effb0" /> \
  <img width="878" height="53" alt="image" src="https://github.com/user-attachments/assets/b53cce6c-334b-4267-81af-43d8842af519" /> \
  <img width="961" height="55" alt="image" src="https://github.com/user-attachments/assets/f1e0ed23-3ebe-42ca-971e-f4eb39b75014" /> 

### Editting `/source/ahf2d.h` $\longrightarrow$ `/adiabatic_spheroid/ahf2d.h`

Boundary conditions for the apparent horizon finder should also be modified if one needs to find an apparent horizon. The necessary modifications are indicated below. 

- Turn on the following code lines: \
  <img width="1101" height="652" alt="image" src="https://github.com/user-attachments/assets/b1a8b0c1-ca65-41f6-8650-8c10714fa71e" />

- Change the boundary condition in the beginning of the Poisson solver: \
  <img width="1122" height="167" alt="image" src="https://github.com/user-attachments/assets/13bee754-bb29-4aa1-9f45-93e4d4262b7b" />

- Turn off the following code lines: \
  <img width="855" height="58" alt="image" src="https://github.com/user-attachments/assets/cc2259a3-6a50-4a92-83e6-2adf25815edb" /> \
  <img width="887" height="81" alt="image" src="https://github.com/user-attachments/assets/fa62568b-f338-4e3f-85ec-712351b0fa60" />

- Change the last boundary setting: \
  <img width="762" height="57" alt="image" src="https://github.com/user-attachments/assets/ef2f4b5e-357a-426f-b69e-f3de4432d499" />

- One can check whether the apparent horizon finder works by setting the parameter value for continue to 1 in `par_ini.d`, which enables one to run the program from the initial data stored in `ini_all.dat`. Then the initial data is compatible with the new boundary conditions, and one can find an apparent horizon in the initial data through the apparent horizon finder if the modifications are appropriate. 

## How to run

- You may create `/adiabatic_spheroid` directory at the top of the COSMOS directory by doing the command as \
  `./makecosmos.sh adiabatic_spheroid`. \
  If the `/adiabatic_spheroid` directory is created successfully at the top of the COSMOS directory, you are ready to compile and run.

- The last step is to move to the `/adiabatic_spheroid` directory as `cd adiabatic_spheroid`, do `make` there, and run the executable output as `./cosmos`.


