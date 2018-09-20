iv. Fit 1-directional TRPES

In this widget one can do a global fit of TRPES spectra, provided only one laser acts as the pump laser.

![](https://github.com/AnjaTRPES/TRPES-simulator/blob/master/images%20wiki/Fit_unidirectional_1.png)

The following functionalities are provided in respect to the upper picture:

(a) These three buttons allow to transfer either the simulated unidirectional TRPES, the reconstructed TRPES from the SVD widget, or load an experimental TRPES. The data format for the experimental TRPES is explained in [ the SVD analysis.](https://github.com/AnjaTRPES/TRPES-simulator/wiki/SVD-analysis)

In the subwidget TRPES:

(b) Here the user can subtract a time-independent background (usually the time before pump-probe overlap).

(c) Here the user can either select a subdataset (useful here in this example as there is no data above 3 eV). He could also invert the time-axis, as the fit supposes that the dynamic goes to the positive time-direction.

![](https://github.com/AnjaTRPES/TRPES-simulator/blob/master/images%20wiki/Fit_unidirectional_2.png)

In the subwidget time, the user defines the starting parameters of the fit:

(a) This changes just the display of the summed decay trace shown in the figure right below it, it has no influence on the fit whatsoever.

(b) Here the user can determine the kinetic model. The default is a sequential model as described in [Simulating unidirectional TRPES](https://github.com/AnjaTRPES/TRPES-simulator/wiki/Simulate-unidirectional-TRPES), but by checking the 'Parallel' checkbox, a parallel kinetic model is presumed instead.

(c) This is exactly the same functionality as in [Simulating unidirectional TRPES](https://github.com/AnjaTRPES/TRPES-simulator/wiki/Simulate-unidirectional-TRPES). Each fit parameter can be held fixed (useful e.g. for the IRF or the pos of time-zero if independently determined) or left open to fitting. If the checkbox 'floating t0' is fixed, the t0 is allowed to be varied for each energy-trace.

(d) Once good starting values for the fit are entered, the user determines the maximum of Fit iterations (default 50) before starting to fit by clicking on the button 'Fit!'. Depending on the starting values and on the kinetic model assumed, this might take a while. Each time-step is printed in the idle with the updated values. 

(e) Once the fit has converged (or the maximum number of Fit iterations has been reached), the optimum fit TRPES will be shown, and the lower widgets will be populated. These consist of four widgets:
    * Overview Results: These show the optimised fitting parameters. If the fit did not converge, the uncertainty displayed will be +- Inf.
    * Optimisation: Here one can see how the error changed during the optimisation
    * DAS: shows the decay-associated spectra. The DAS can be normalised for display by right-click on the graph and checking 'Normalize the DAS'.
    * Decays: shows the different populations with time. 

(f) With the menu-box on the right, the user can look at the residuals of the fit, or click on "Save Fit Results". This saves the following files: 2D_TRPES_original.csv, 2D_TRPES_fitted.csv, 2D_TRPES_residual.csv, decays, DAS, and a text file with the text displayed in the subwidget 'Overview Results'.
