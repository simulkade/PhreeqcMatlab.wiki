Welcome to the PhreeqcMatlab wiki! PhreeqcMatlab is (trying to be) a wrapper around PhreeqcRM with (hopefully) lots of extra Matlab-like (or Matlabesque) functionality.

# Single cell solver

# Transport solvers
PhreeqcMatlab has its own transport solver, viz. `PhreeqcAdvection` and `PhreeqcTransport` that read the phreeqc keywords from the `ADVECTION` and `Transport` blocks of phreeqc input files. There are some extra keywords that are specific to the `PhreeqcMatlab`. Those keywords are defined here:

## Advection keywords
