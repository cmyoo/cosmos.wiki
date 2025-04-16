Here we will only describe how to perform test calculations and how to check them. \
We will not go into the details of the setup here, so please refer to the following PDF file in the source directory.: [sample_pert.pdf](https://github.com/user-attachments/files/19769565/sample_pert.pdf). \
The main differences from the original source files in this sample code are described in [diff_sample_pert.pdf](https://github.com/user-attachments/files/19769558/diff_sample_pert.pdf)


### How to compile and run
1. Check if your computer meets the [required system environments](Required-system-environments).
2. Download the source code and move to the "cosmos/s
ource/adiabatic_spherical" directory.
3. (If needed) Appropriately rewrite the "makefile". 
4. Compile it by "make". 
5. (If needed) Set the number of threads you use by "export OMP_NUM_THREADS=\#". 
6. Run it by "./cosmos". 

### How to check the result
* Files expected to be generated: \
"our_AHfig.dat": Shape of the apparent horizon\
"out_AH.dat": Time evolution of geometrical variables of the apparent horizon\
"out_jkz.dat": Variables on $z$-axis as functions of $z$\
"out_jyl.dat": Variables on $y$-axis as functions of $y$\
"out_xkl.dat": Variables on $x$-axis as functions of $x$\
"out_xyl.dat": Variables on $xy$-plane as functions of $x$ and $y$\
"out_xkz.dat": Variables on $xz$-plane as functions of $x$ and $z$\
"out_const.dat": Time evolution of constraint violations

