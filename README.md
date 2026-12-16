This repository contains the code for the photochemical kinetic model presented in Dahl et al. Cell Rep. Phys. Sci. 2026. 

This code has been published as a software record (SWR 27-035) and is available at https://doi.org/10.11578/dc.20261216.1

The model contains five primary components:

* photochem_params.txt (and fit_params.txt)
  This file specifies the model parameters including the rate constants, equilibrium constants, concentrations, illumination power, and light pathlength. Parameters can also be specified in the file fit_params.txt which is read my the script time_dependence.py. The parameters specified in fit_params.txt supercede those specified in photochem_params.txt and should be specified in the following order, $k_{ET}$, $k_{HT(HQ)}$, $k_{ET(BQ)}$, $k_{BET}$, $k_{HP2}$, $k_{HP3}$, $k_{HP4}$, $k_{re}$, $k_{oa}$, $k_{to}$. Additional parameters can be specified this way, or the order can be changed, by updating line 12 of time_dependence.py.
* photochem_turnover.py
  This script computes the rates of catalytic electron delivery, catalyst (MoFe protein) oxidation, and donor-acceptor exchange from the specified model parameters.
* product_formation.py
  This script feeds the specified model parameters through the photochem_turnover script and incorporates the computed rates into the rate equations for the N2 reduction reaction. The rates equations are integrated using the 4th-order Runge-Kutta method using an adaptive timestep. Throughout the integration process, the photochem_turnover script is rerun, updating the photochemical rates as the reactant and product concentrations change over time.
* Master.py
  This file contains classes specifying different versions of the Lowe-Thorneley kinetic scheme for N2 reduction in matrix form.
* time_dependence.py
  This file specifies initial conditions such as illumination time, SED concentration, the N2 partial pressure, and H2 partial pressure. This file initiates model evaluation. This script also reads fit parameters from the file fit_params.txt. To simulate product formation kinetics, this script should be run.


This repository also contains the scripts needed to fit the model parameters to experimental datasets and to compute the covariances between model parameters. Details on these two processes can be found in the directories, "kinetic_fits" and "FIM".

