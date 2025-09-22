## Tutorial 1: changing initial data 

Let us consider the two peaks located at $X=-d$ and $d$ with the same amplitude for the initial curvature perturbation. 
How to introduce the initial condition is explained below. For simplicity, we begin with the files for the time evolution sample of the adiabatic spherical initial condition. 


$$
\zeta=-2\ln \Psi=-\mu\left\[\exp\left(-\frac{1}{6}k^2\left((X+d)^2+Y^2+Z^2\right)+\exp\left(-\frac{1}{6}k^2\left((X-d)^2+Y^2+Z^2\right)\right)\right)\right\]W(R),
$$

where $R^2=X^2+Y^2+Z^2$ and the function $W(R)$ is given by [\[3\]](#ref-3)

$$
W(R;R_{\rm W},L)=\left\\{
\begin{array}{ll}
1&{\rm for}~0\leq R \leq R_{\rm W} \\
1-\frac{\left(\left(R_{\rm W}-L\right)^6-\left(L-R\right)^6\right)^6}{\left(R_{\rm W}-L\right)^{36}}&{\rm for}~R_{\rm W} \leq R \leq L
\\
0&{\rm for}~L \leq R
\end{array}\right.
$$

with $R_{\rm W}=0.8L$.

## How to edit files

### Creating a working directory

- Copy the directory `/sample/adiabatic_spherical` to `/sample/two_peaks`

### Editting `/two_peaks/cosmos.cpp`

- Introduce the initial data setting function `fmv->initial_two_peaks(mu,kk,xi2)`, where we reuse the parameter `xi2` as the peak location $d$. The function is newly defined in `cosmos_initial.cpp` and listed in `cosmos.h`. \
  <img width="502" height="337" alt="image" src="https://github.com/user-attachments/assets/4a91e2a7-0e7e-41eb-83ff-86b198b27b2a" />

### Editting `/source/cosmos.h` $\rightarrow$ `/sample/two_peaks/cosmos.h`

- Add the declaration of the function `void initial_two_peaks(double mu,double k,double xi2)` and `void set_Psi_two_peaks(double mu,double k,double xi2)`. \
  <img width="427" height="285" alt="image" src="https://github.com/user-attachments/assets/89033aae-0b13-4c86-bbca-f662725396fa" />

### Editting `/source/cosmos_initial.cpp` $\rightarrow$ `/sample/two_peaks/cosmos_initial.cpp`

- Add the definition of `void Fmv::initial_nonsph(double mu,double k,double xi2)`. \
  <img width="452" height="205" alt="image" src="https://github.com/user-attachments/assets/e8e036b5-750e-4cb4-9eca-56bfc69d9326" /> \

- Add the definition of `void Fmv::set_Psi_two_peaks(double mu,double kk,double xi2)`. \

### Editting `/two_peaks/par_ini.d`

- Set the parameter value for continue to "0". 
- Change the value of the parameter `xi2` to, e.g., "0.2". \
  <img width="370" height="150" alt="image" src="https://github.com/user-attachments/assets/143ee0f6-5716-491a-afc3-0166acfda3dc" /> \
- Change the maximum step of the main loop if necessary. 

## How to run

- You may create `/two_peaks` directory at the top of COSMOS directory by doing the command
as 

`./makecosmos.sh two_peaks`.

If the `/two_peaks` directory is created successfully at the top of COSMOS directory, you are ready to compile and run the code with the simplest setup.


### 3. Compiling and Running the Code

The last step is to move to the `/flat_simplest` directory as `cd flat_simplest`, do `make` there, and run the executable output as `./cosmos`.

- This starts the numerical relativity simulation with the simplest setup explained [here](Sample-Flat-Test).



