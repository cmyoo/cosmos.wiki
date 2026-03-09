Here we will only describe how to perform test calculations and how to check them.
We describe the setup [here](Note-for-the-time-evolution-sample-of-the-single-mode). 
The main differences from the original source files in this sample code are described in [Differences for sample_pert](Differences-for-sample_pert)


### How to compile and run
1. Check if your computer meets the [required system environments](Required-system-environments).
2. Download the source code
3. Type "./makecosmos.sh sample_pert", then `/sample_pert` directory is created. 
3. Move to the `/sample_pert` directory and compile it with "make". 
4. (If needed) Set the number of threads you use by "export OMP_NUM_THREADS=\#". 
5. Run it by "./cosmos". 

### How to check the result
* Check the [files expected to be generated](Structures,-Compile-and-run-(COSMOS)#files-expected-to-be-generated).

* Make sure that "Tests passed." is output at the end of the standard output. \
  One can also check consistency from the contents of the file "out_diff.dat". \
  The values in "out_diff.dat" show the differences from the expected values listed in "exp_xkl.dat". \
  The values are expected to be less than $\sim 10^{-10}$. \
  (Most of the values are expected to be at a level of machine precision. \
  But values of constraint violations, such as "ham", "hamn", "nM_z", and "M_z", may be slightly larger due to cancellation errors). 

* Plot the profile of $\kappa$ (see [Note for the sample of the single mode](Note-for-the-time-evolution-sample-of-the-single-mode) for the definition) by using the 1st ($x$ coordinate values) and 22nd (the values of the trace of the extrinsic curvature) columns in "out_xkl.dat". 

    - You can run the gnuplot script inside `gnuplot` as `load "show.gpl"` to get the following figure:
       <img width="485" height="357" alt="image" src="https://github.com/user-attachments/assets/87e2a219-bcb4-44b6-8bca-b56f8a711c1b" />

