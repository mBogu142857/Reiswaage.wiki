# How does the app work? 
### Before starting the measurement series, some parameters have to be defined beforehand:

* 'total elements' - enter the total number of elements to be measured into the field
* 'offset element' - you can choose whether an offset element should be considered or not
* 'estimated device precision' - set the estimated/indicated precision of the measuring device.
* 'weighing strategy' - select the strategy for your acquisition campaign, either n choose k (n: total elements available, k: elements considered for one measurement) all elements to perform all possible 2^n measurements, or ternary sequence strategy to do 3^n measurements

### Select 'Start' to begin the acquisition with the first measurement: 
When the value for the first measurement is determined, enter it to the field 'measured weight' and confirm by enter key. The second measurement is selected in the binary list automatically, where each binary number stands for one element to be measured. '0' indicates that the element is not considered, '1' shows that the element contributes to the current result. The leading index shows the number of the current measurement. The lists 'add element(s)' and 'remove element(s)' give the elements that have to be exchanged from the last to the currently selected measurement. The field above the 'remove element(s)' window lists the elements of the last measurement performed. The progress of the acquisition campaign is indicated by the bottom middle gauge next to the binary list of elements.

### Visual feedback during measurement
The three figures on the right-hand side indicate the current results and analysis: - top diagramme - residuals of each element's value against the number of measurements to be performed, the title indicates the current estimation of the element's values. - middle diagramme - difference of the first estimation to the currently estimated values for each element. - bottom diagramme - residuals plotted against the total value taken for one measurement.

### All measurements done - what now?
When all measurements were performed, or even in an intermediate state, the results can be stored via the 'Save' button as .csv or .xlsx file. 
The app can be re-set to its initial state by the red-circle-arrow button in the top middle area. Beware, all data recorded so far will be lost! 

Find the recorded data in the exported file and apply, e.g., a linear regression approach to estimate the individual elements' values. Analyze the residuals and find, how well your measuring device or you performed.
