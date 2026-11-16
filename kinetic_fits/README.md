The files in this directory are used to fit the kinetic model to experimental datasets.

The script fit_kinetics.py utilizes the scipy.optimize function minimize to implement a Nelder-Mead algorithm
to minimize the RMSD computed between the product populations predicted by the model and those that were
measured experimentally. The script in this directory is set up to fit the data for NC2:MoFe protein biohybrids
as presented in Figure 3 of Dahl et al. Cell Rep. Phys. Sci. 2026.


To run the an optimization, the scripts included in the NC2 simulation directory should be copied into the fitting
directory, or added to the file path. Then, to run the optimization run,

python fit_kinetics.py


Due to a relatively long runtime for each simulation, we ran the optimization on a computing cluster.
