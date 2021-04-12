# LinearRegressionDLL
## View
### LinearRegressionGraph.xaml
The LinearRegressionGraph.xaml file has a canvas with two path elements drawn on it:
1) Blue path - represents the points with valid values.
2) Red path - represents the anomaly points that are deviated from the regression line
Each path is binded to VMCorrelatedPoints property and using converters, they display only the points they should.

In the code behind, the user control draws the x and y axes and the linear regression line on the canvas, and draws only the necessary points at current time. It get's the data from LinearGraphViewModel data member.

The UserControl of LinearRegressionGraph.xaml implements the interface 'IAbstractDetector', which allows it to get loaded to the app dynamically by the user.

## View-Model
### LinearGraphViewModel.cs
The view model is the DataContext for the view. It implements 'INotifyPropertyChanged' interface and it has an instance of LinearRegressionDetector model as a property.
The view model gets the points calculated by the linear regression learned model and normalize them to fit in the canvas with the right proportions.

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
The MinCircleGraph.xaml file has a canvas with two path elements drawn on it:
1) Blue path - represents the points with valid values.
2) Red path - represents the anomaly points that are outside of the correlation circle borders.
Each path is binded to VMCorrelatedPoints property and using converters, they display only the points they should.

In the code behind, the user control draws the x and y axes and the minimum circle on the canvas, and draws only the necessary points at current time. It get's the data from MinCircleViewModel data member.

The UserControl of MinCircleGraph.xaml implements the interface 'IAbstractDetector', which allows it to get loaded to the app dynamically by the user.

## View-Model
### MinCircleViewModel.cs

The view model is the DataContext for the view. It implements 'INotifyPropertyChanged' interface and it has an instance of MinCircleDetector model as a property.
The view model gets the points calculated by the minimum circle learned model and normalize them to fit in the canvas with the right proportions.

## Model  ​
### MinCircleDetector.cs
This detector finds anomalies between it's own pre-processed model (which was built from reg_flight.csv file) and the .csv file which is given by the user (such as anomaly_flight.csv).

Because the model can't be changed, all the data about the correlated features was processed once, and saved in a .csv file (which is a resource file in the .dll).

When the user enters a .csv file, the .dll file loads the data of the pre-processed model in order to search for anomalies between features that are correlated.

Anomalies are detected by calculating the distance between the minimal circle that was created for the correlated features (which is stored in the pre-processed model), and a given Point (that is created by the data of the current line in the input .csv file) - if the distance is bigger than the radius of the circle - there is an anomaly.

In order to draw points properly in MinCircleGraph.xaml, the detector saves a list of DrawPoint objects, which stores data about the location of the point (where the point should be drawn over the graph) and stores data about the point type (if the point is deviated or not).

## UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/MinCircleuml.png)
# Future DLLs
Each DLL the app can interface with, must implement 'IAbstractDetector' in the user control. The interface only requires to implement a string Feature property with 'get' and 'set' options, and an int of currentLineIndex property with 'get' option.
Also, The userControl must have a Constructor that gets a string represents the csv file path. 