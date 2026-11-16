This directory contains the code necessary to compute the Fisher information matrix, covariance matrix, 
and correlation matrix for the fit to the NC2:MoFe protein dataset. The directory "r0/" contains the 
simulation with unperturbed fit parameters, and the rest of the directories "r1/" to "r10/" contain 
simulations in which one of the fit parameters is perturbed. The simulations in these directories were 
run separately, using the run_analysis.py script. Following the successful completion of all eleven 
simulations, the calculation of the covariance and correlation matrices was completed by running the
script construct_matrices.py.


To perform this analysis, the script run_analysis.py should be run in each directory containing either
the unperturbed, or perturbed simulation parameters. This analysis also requires the scripts, 
photochem_turnover.py, product_formation.py, and Master.py which can be found in the NC1_simulation/, and 
NC2_simulation/ directories.

