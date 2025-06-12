## Prerequisites

COSMOS is assumed to run in a linux-like environment including the Windows Subsystem for Linux (WSL).  COSMOS requires the following software for compiling and running.

 - GNU Make (make): This may be installed in most unix-like systems.
 - B shell (bash): Any shell can run the code, but it differs how to set an environment variable like OMP\_NUM\_THREADS.  In our document, bash is assumed to set such environment variables.
 - C++ compiler (g++): COSMOS is well-tested with the GCC, but Intel Compiler or PGI Compiler may also be used.
 - OpenMP (Optional): It saves the simulation time when your PC has more CPUs.
 
