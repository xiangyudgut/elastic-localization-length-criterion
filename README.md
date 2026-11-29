# Elastic localization in finite structures

Mathematica notebooks accompanying *Quantitative assessment of the infinite-domain approximation for elastic localization in finite structures and its implications for weakly nonlinear analysis* by Xiang Yu.

The notebooks address two questions. At a given load, how long must a structure be for the infinite-domain solution to approximate the finite-domain solution to within a prescribed error? How does the range of validity of the weakly nonlinear approximation change with length? Here $L$ denotes the structural half-length.

| Notebook | Calculations |
| --- | --- |
| [Membrane tube: infinite-domain approximation](membrane-tube-infinite-domain-approximation.nb) | Reproduces the Section 5.6 figures for localized bulging, including the length threshold, maximum relative error and its upper bound, loading curves, and radius profiles at four pressures for $L=10$. |
| [Membrane tube: weakly nonlinear validity](membrane-tube-wnl-validity-scaling.nb) | Computes the stretch increment at which the finite-domain weakly nonlinear approximation reaches a specified relative error. The notebook compares 1% and 10% tolerances and illustrates the $L^{-2}$ scaling of the validity range. |
| [Twisted rod: infinite-domain approximation](twisted-rod-infinite-domain-approximation.nb) | Reproduces the Section 6.3 figures for $q=1$ and $L=10$. It computes the finite-rod solution from the first integral, compares it with the analytical infinite-rod solution, and plots the error alongside its theoretical upper bound. |

## Running the notebooks

Each notebook is self-contained and includes saved output. To reproduce the calculations, download the desired notebook, open it in Mathematica, and choose **Evaluation → Evaluate Notebook**. The final export cells in the membrane-tube and twisted-rod infinite-domain notebooks write the figures to the `figures/` directory beside the notebook. The twisted-rod notebook also exports the numerical data as `figures/rod-sweep.csv`.
