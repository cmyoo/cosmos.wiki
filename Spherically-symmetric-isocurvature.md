Here we will only describe how to perform test calculations and how to check them.
We describe the setup [here](Note-for-the-time-evolution-sample-of-a-massless-scalar-iso-curvature-system). 
The main differences from the original source files in this sample code are described in [Differences for scalar_iso](Differences-for-scalar_iso)

### How to compile and run
1. Check if your computer meets the [required system environments](Required-system-environments).
2. Download the source code
3. Type "./makecosmos.sh scalar_iso", then the`/scalar_iso` directory is created. 
3. Move to the `/scalar_iso` directory and compile it with "make". 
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
  <img width="551" height="283" alt="image" src="https://github.com/user-attachments/assets/2dca0002-3753-4b3d-8562-2ef92e1aacb0" />


* Plot the lapse function on the $x$-axis by using the 1st and 2nd columns in "out_xkl.dat". \
  You can run the gnuplot script inside `gnuplot` as `load "alp.gpl"` to get the following figure: \
  <img width="487" height="358" alt="image" src="https://github.com/user-attachments/assets/43b947ff-8a5d-43a2-891b-d96bbcd32f91" />

* Plot the lapse function on the $xy$-plane by using the 1st, 2nd and 3rd columns in "out_xyl.dat". \
  You can run the gnuplot script inside `gnuplot` as `load "alp_2d.gpl"` to get the following figure: \
  <img width="556" height="401" alt="image" src="https://github.com/user-attachments/assets/fa00b9e8-f378-4f6b-8f6e-ee3b4b02fdb6" />

* Plot the scalar field values on the $x$-axis by using the 1st and 48th columns in "out_xkl.dat". \
  You can run the gnuplot script inside `gnuplot` as `load "phi.gpl"` to get the following figure: \
  <img width="626" height="467" alt="image" src="https://github.com/user-attachments/assets/368689d3-6a35-4927-8f48-484ca53e13e6" />

* Plot the scalar field values on the $xy$-plane by using the 1st, 2nd and 49th columns in "out_xyl.dat". \
  You can run the gnuplot script inside `gnuplot` as `load "phi_2d.gpl"` to get the following figure: \
  <img width="546" height="406" alt="image" src="https://github.com/user-attachments/assets/22f13bec-a69c-4357-97c9-9c7367be181c" />

