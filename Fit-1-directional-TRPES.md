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
(b) Here the user can determine the kinetic model. The default is a sequential model as described in 
