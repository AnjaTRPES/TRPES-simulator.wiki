i. Simulate unidirectional TRPES

This widget allows to simulate unidirectional TRPES, assuming a sequential mechanism of the type: A--(tau_1)-->B--(tau_2)-->C--(tau_3)-->D, where the mechanism can be stopped after B. Each state A to D possess its own photoelectron spectrum, called decay-associated-spectrum or DAS for short. The 2D TRPES is therefore the multiplication of the DAS with its temporal evolution.

This Widget contains two subwidgets "PE" and "time" (first figure, a). In the subwidget PE one specifiy the DAS for each state (first Figure c) as a superposition of gaussians, (First figure b). In the subwidget time one can then pick the model(second figure, a), determine the corresponding time-constants, intensities as well as the instrument response function (IRF) and time zero (position) (second figure, b), as well as whether the final state can be ionised by the laser or not (second figure, c). 
Following models are available:
* mono-exp: A--(tau_1)-->B, where B is dark
* A--(tau_1)-->B--(tau_2)-->C, where C is dark
* A--(tau_1)-->B--(tau_2)-->C--(tau_3)-->D, where D is dark
These models can be combined with the offset options:
* No offset: final state is dark
* Final offset: Final state is ionizable, DAS is determined in the widget "PE"
* Offset?: Assumes a parallel ionization channel which has an infinite lifetime

Noise can also be added to the final photoelectron spectrum (below the 2D spectrum). Please note that the axis of all TRPES spectra can be changed to logarithmic by right-click on the figure and selecting it from the menu. Please also note that there is no saving button in this widget-but that it can be transfered e.g. from the "SVD analysis" widget and saved there.

![subwidget PE, where the decay-associated-spectrum (DAS) of tau_2(state B) is displayed.](https://github.com/AnjaTRPES/TRPES-simulator/blob/master/images%20wiki/simulate%20uni-directional_energy.png)

![](https://github.com/AnjaTRPES/TRPES-simulator/blob/master/images%20wiki/simulate%20uni-directional_time.png)
