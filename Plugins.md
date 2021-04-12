# LinearRegressionDLL
## View
### LinearRegressionGraph.xaml
## View-Model
### LinearGraphViewModel.cs
## Model ​
### LinearRegressionDetector.cs
This detector finds anomalies between it's own pre-processed model (which was built from reg_flight.csv file) and the .csv file which is given by the user (such as anomaly_flight.csv).

Because the model can't be changed, all the data about the correlated features was processed once, and saved in a .csv file (which is a resource file in the .dll).

When the user enters a .csv file, the .dll file loads the data of the pre-processed model in order to search for anomalies between features that are correlated.

Anomalies are detected by calculating the deviation between the regression line that was created for the correlated features (which is stored in the pre-processed model), and a given Point (that is created by the data of the current line in the input .csv file) - if the deviation is bigger than the detected threshold - there is an anomaly.

In order to draw points properly in LinearRegressionGraph.xaml, the detector saves a list of DrawPoint objects, which stores data about the location of the point (where the point should be drawn over the graph) and stores data about the point type (if the point is deviated or not).

## UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/LinearRegressionDLLuml.png)
# MinCircleDLL
## View
### MinCircleGraph.xaml
## View-Model
### MinCircleViewModel.cs
## Model ​
### MinCircleDetector.cs
This detector finds anomalies between it's own pre-processed model (which was built from reg_flight.csv file) and the .csv file which is given by the user (such as anomaly_flight.csv).

Because the model can't be changed, all the data about the correlated features was processed once, and saved in a .csv file (which is a resource file in the .dll).

When the user enters a .csv file, the .dll file loads the data of the pre-processed model in order to search for anomalies between features that are correlated.

Anomalies are detected by calculating the distance between the minimal circle that was created for the correlated features (which is stored in the pre-processed model), and a given Point (that is created by the data of the current line in the input .csv file) - if the distance is bigger than the radius of the circle - there is an anomaly.

In order to draw points properly in MinCircleGraph.xaml, the detector saves a list of DrawPoint objects, which stores data about the location of the point (where the point should be drawn over the graph) and stores data about the point type (if the point is deviated or not).

## UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/MinCircleuml.png)
# Future DLLs
`ADD AN EXPLANATION AS FOR WHY FUTURE DLLS COULD BE SUPPORTED BY OUR PRODUCT AND UNDER WHICH ASSUMPTIONS (IMPLEMENTING AN INTERFACE)`
