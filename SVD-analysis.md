iii. SVD analysis

![](https://github.com/AnjaTRPES/TRPES-simulator/blob/master/images%20wiki/SVD%20analysis.png)

This subwidget allows a SVD data analysis. It basically decomposes the TRPES matrix as a weighted sum of energy*times spectra. Please note that no kinetic model is implied! An SVD analysis is a purely mathematical model-for more details on this procedure see [1-3].

Following functionalities are implemented: With the buttons in (a), one can load the previously simulated unidirectional or bidirectional TRPES, or load an experimental TRPES, and then either save those or the SVD reconstructed TRPES. The following data format is required to load experimental TRPES:
* The file-ending has to be .csv
* the 2D spectra have to be in matrix form, where the first line are the energy values(in eV), the first column the time values (in ps), and the rest of the matrix are the z-values. The value in the first row, first column is ignored. The seperator between the values should be a comma (,). 
* If in doubt about the format, save a simulated TRPES to have a closer look!

Once a TRPES is loaded or transferred, an SVD analysis of the provided matrix will be carried out automatically. If desired, however, the user can subtract a background (b) from the z-matrix and a new SVD analysis will be carried out automatically. 
The results of the SVD analysis are plotted in the four graphs: The upper, left TRPES shows the original TRPES; the right upper TPRES shows either the reconstructed TRPES or the residual (selectable in the dropdown menu d). The two lower graphs show the time traces (left) and energy traces (right), and the number of included traces can be selected with the spinbox c. The SVD weights (e) consists of two columns: The weights show how much those particular traces contribute to the TRPES spectrum, and the autocorr value can be taken as an indicator of whether this weight is significant or not. The autocorr values basically gives an indication of how much the plotted traces change sign. For a relevant value, the autocorr value will be close to 1, whereas anything below 0.5 can be considered closer to noise than to real signal.

[1] http://web.mit.edu/be.400/www/SVD/Singular_Value_Decomposition.htm

[2] https://en.wikipedia.org/wiki/Singular-value_decomposition

[3] Satzger, Helmut: Untersuchung initialer Schritte der Peptidfaltung mit Ultrakurzzeitspektroskopie (2004), Dissertation LMU München