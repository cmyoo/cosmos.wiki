Here we will only describe how to perform test calculations and how to check them.
We describe the setup [here](Note-for-the-time-evolution-sample-of-an-adiabatic-spherical-case). 
The main differences from the original source files in this sample code are described in [Differences for adiabatic_spherical](Differences-for-adiabatic_spherical)

### How to compile and run
1. Check if your computer meets the [required system environments](Required-system-environments).
2. Download the source code
3. Type "./makecosmos.sh adiabatic_spherical", then the`/adiabatic_spherical` directory is created. 
3. Move to the `/adiabatic_spherical` directory and compile it with "make". 
4. (If needed) Set the number of threads you use by "export OMP_NUM_THREADS=\#". 
5. Run it by "./cosmos". 

### How to check the result
* Check the [files expected to be generated](Structures,-Compile-and-run-(COSMOS)#files-expected-to-be-generated).

* Make sure that "Tests passed." is output at the end of the standard output. \
  One can also check consistency from the contents of the file "out_diff.dat". \
  The values are expected to be less than $\sim 10^{-10}$. \
  (Most of the values are expected to be at a level of machine precision. \
  But values of constraint violations, such as "ham", "hamn", "nM_z", and "M_z", may be slightly larger due to cancellation errors). 

* Plot the apparent horizon profile by using "out_AHfig.dat". \
  You can run the gnuplot script inside `gnuplot` as `load "AH.gpl"` to get the following figure: \
  <img width="375" height="211" alt="image" src="https://github.com/user-attachments/assets/d6f2d68f-a8a1-4c80-b537-1d59c357ea35" />

* Plot the lapse function on the $x$-axis by using the 1st and 2nd columns in "out_xkl.dat". \
  You can run the gnuplot script inside `gnuplot` as `load "alp.gpl"` to get the following figure: \
  <img width="620" height="462" alt="image" src="https://github.com/user-attachments/assets/861faa92-405a-49be-8ff4-e3d73e25640b" />

* Plot the lapse function on the $xy$-plane by using the 1st, 2nd and 3rd columns in "out_xyl.dat". \
  You can run the gnuplot script inside `gnuplot` as `load "alp_2d.gpl"` to get the following figure: \
  <img width="552" height="387" alt="image" src="https://github.com/user-attachments/assets/7a1247dd-abe7-4f48-80e4-8bb878defd5c" />
