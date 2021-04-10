# View
## Graph.xaml
Consists of 3 canvases presenting the graphs and a ListView of features to choose from. The user can select a feature from the list, and view the flight data in a graph, along with its correlated feature's data, and a graph showing the correlated features' data from the last 30 seconds in comparison to the regression line.

The list presents all features using data binding to GraphViewModel's ColNames property. Feature selection invokes a call to update the graphs' data.

The code-behind is responsible for drawing the axes of the graphs, and constantly asking GraphViewModel for the points to draw. It then draw the plots and points on the canvases.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Graph.png)
# View-Model
## GraphViewModel.cs
Stores relevant properties which Graph.xaml is bound to and acts as the DataContext of Graph.xaml. It connects Graph.xaml and GraphModel, and updates Graph.xaml by implementing the INotifyPropertyChanged interface and notifying when properties change.  
# Model
## GraphModel.cs
Performs all necessary calculations for fetching data and fitting all lines and points to the existing dimensions. it sends the information to Graph.xaml through GraphViewModel and informs it regarding any update of property by implementing the INotifyPropertyChanged interface.
# UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Graphuml.png)