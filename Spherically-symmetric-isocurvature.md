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

* Check the contents of the file "out_diff.dat". \
  The values show the differences from the expected values listed in "exp_xkl.dat". \
  The values are expected to be less than $\sim 10^{-10}$. \
  (Most of the values are expected to be at a level of machine precision. \
  But values of constraint violations, such as "ham", "hamn", "nM_z", and "M_z", may be slightly larger due to cancellation errors). 

* Plot the apparent horizon profile by using "out_AHfig.dat". \
  You can run the gnuplot script inside `gnuplot` as `load "AH.gpl"` to get the following figure: \
  <img width="551" height="283" alt="image" src="https://github.com/user-attachments/assets/2dca0002-3753-4b3d-8562-2ef92e1aacb0" />


* Plot the lapse function on the $x$-axis by using the 1st and 2nd columns in "out_xkl.dat". \
The gnuplot command to get the left panel in Fig. 4 in [scalar_iso.pdf](https://github.com/user-attachments/files/19770174/scalar_iso.pdf) is the following. \
`plot \` \
`"out_xkl.dat" ind 0 usi 1:2 ti "lowest layer" with lp,\` \
`"out_xkl.dat" ind 1 usi 1:2 ti "1st FMR layer" with lp,\` \
`"out_xkl.dat" ind 2 usi 1:2 ti "2nd FMR layer" with lp`

* Plot the lapse function on the $xy$-plane by using the 1st, 2nd and 3rd columns in "out_xyl.dat". \
The gnuplot command to get the right panel in Fig. 4 in [scalar_iso.pdf](https://github.com/user-attachments/files/19770174/scalar_iso.pdf) is the following. \
`splot \` \
`"out_xyl.dat" usi 1:2:3 ind 0 ti "lowest layer" w l,\` \
`"out_xyl.dat" usi 1:2:3 ind 1 ti "1st FMR layer" w l,\` \
`"out_xyl.dat" usi 1:2:3 ind 2 ti "2nd FMR layer" w l`


* Plot the scalar field values on the $x$-axis by using the 1st and 48th columns in "out_xkl.dat". \
The gnuplot command to get the left panel in Fig. 5 in [scalar_iso.pdf](https://github.com/user-attachments/files/19770174/scalar_iso.pdf) is the following. \
`plot \` \
`"out_xkl.dat" ind 0 usi 1:48 ti "lowest layer" with lp,\` \
`"out_xkl.dat" ind 1 usi 1:48 ti "1st FMR layer" with lp,\` \
`"out_xkl.dat" ind 2 usi 1:48 ti "2nd FMR layer" with lp`

* Plot the scalar field values on the $xy$-plane by using the 1st, 2nd and 49th columns in "out_xyl.dat". \
The gnuplot command to get the right panel in Fig. 5 in [scalar_iso.pdf](https://github.com/user-attachments/files/19770174/scalar_iso.pdf) is the following. \
`splot \` \
`"out_xyl.dat" usi 1:2:49 ind 0 ti "lowest layer" w l,\` \
`"out_xyl.dat" usi 1:2:49 ind 1 ti "1st FMR layer" w l,\` \
`"out_xyl.dat" usi 1:2:49 ind 2 ti "2nd FMR layer" w l`

