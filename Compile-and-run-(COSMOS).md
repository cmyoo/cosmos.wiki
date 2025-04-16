### Structure 
* Main file: cosmos.cpp

* header file:  cosmos.h, ahf2d.h

* definitions:  cosmos_bssn.cpp, cosmos_initial.cpp, cosmos_output.cpp, cosmos_boundary.cpp, cosmos_ahf.cpp, cosmos_ipol.cpp, cosmos_fluid.cpp, cosmos_fmr.cpp

* Makefile:  makefile

### Compile and run

* Compile: make

     Choose a compiler by changing the makefile.

* OpenMP: export OMP_NUM_THREADS=#

     Set the number of threads you use.

* Execute:  ./cosmos