# Metadata
## View 
### Compass.xaml 
Compass is bound to the VMHeading property of MetadataViewModel, so the needle shows the flying direction at all time.

`add ps`
### Pitch.xaml
Pitch is bound to MetadataViewModel's VMPitch & VMRoll properties and displays the earth-skies ratio accordingly.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/pitch.png)
### Roll.xaml
Roll is bound to the VMRoll property of MetadataViewModel and shifts the aircraft around accordingly.

`add ps`
### Yaw.xaml
Yaw is bound to the VMSideSlip property of MetadataViewModel and rotates the aircraft around accordingly.

`add ps`
## View-Model 
### MetadataViewModel.cs 
Acts as the DataContext of all of these Controls and keeps updating them by implementing the INotifyPropertyChanged interface.
## Model 
### MetadataModel.cs 
Implements a Singleton design pattern as it is created once and the same instance of the class is used for receiving data and setting properties in DataModel and connecting to the view via MetadataViewModel. It informs in case its properties change by implementing the INotifyPropertyChanged interface.
# Altimeter
## View 
### Altimeter.xaml 
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Altimeter.png)
## View-Model 
### AltimeterViewModel.cs 
## Model 
### AltimeterModel.cs
# Speedometer
## View 
### Speedometer.xaml
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Air-Speed.png)
## View-Model 
### SpeedometerViewModel.cs
## Model 
### SpeedometerModel.cs
# UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Metadatauml.png)