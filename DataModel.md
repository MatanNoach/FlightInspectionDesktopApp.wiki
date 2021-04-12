# DataModel

The DataModel holds, calculates and manipulates the data of the csv file the user entered.
DataModel implements 'INotifyPropertyChanged' interface and Singleton Design pattern.

## CSV Data

The DataModel parses the csv file the user entered, and holds the data in 'DictData' property as a dictionary of feature - key, and list of values - value.

## Linear regression correlation

The DataModel finds for each feature it's most correlative feature (if no correlation was found, sets it as engine_rpm by default), and calculates their regression line. The regression lines are stored in the dictionary 'linRegData' which is made of feature - key, and list of 2 double values 'a' and 'b' (represents the equation y=ax+b).

## Connections

A DataModel instance is set as property for multiple classes so it could share it's data. Most of them are presented in the UML.

# UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/DataModeluml.png)

