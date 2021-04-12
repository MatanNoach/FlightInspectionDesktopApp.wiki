# Metadata
## View 
### Compass.xaml 
Compass is bound to the VMHeading property of MetadataViewModel, so the needle shows the flying direction at all time.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/heading.png)
### Pitch.xaml
Pitch is bound to MetadataViewModel's VMPitch & VMRoll properties and displays the earth-skies ratio accordingly.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/pitchandroll.png)
### Roll.xaml
Roll is bound to the VMRoll property of MetadataViewModel and shifts the aircraft around accordingly.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/roll.png)
### Yaw.xaml
Yaw is bound to the VMSideSlip property of MetadataViewModel and rotates the aircraft around accordingly.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/yaw.png)
## View-Model 
### MetadataViewModel.cs 
Acts as the DataContext of all of these Controls and keeps updating them by implementing the INotifyPropertyChanged interface.
## Model 
### MetadataModel.cs 
Implements a Singleton design pattern as it is created once and the same instance of the class is used for receiving data and setting properties in DataModel and connecting to the view via MetadataViewModel. It informs in case its properties change by implementing the INotifyPropertyChanged interface.
# Altimeter
## View 
### Altimeter.xaml 
The slider's movement of the Altimeter is bound to the VMAltimeter property of MetadataViewModel.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Altimeter.png)
## View-Model 
### AltimeterViewModel.cs 
Acts as the DataContext of Altimeter.xaml and notifies whenever a property change by implementing the INotifyPropertyChanged interface. It Connects between Altimeter.xaml and AltimeterModel.
## Model 
### AltimeterModel.cs
Implements a Singleton design pattern as it is created once and the same instance of the class is used for receiving data and setting properties in DataModel and connecting to the view via AltimeterViewModel. It informs in case its property change by implementing the INotifyPropertyChanged interface.
# Speedometer
## View 
### Speedometer.xaml
Speedometer is bound to the VMAirSpeed property of MetadataViewModel, so the speedometer shows the speed value at all time.

The speedometer's movement is related to the VMSpeedometerAngle property of SpeedomterViewModel, which is calculated in SpeedometerModel.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Air-Speed.png)
## View-Model 
### SpeedometerViewModel.cs
Acts as the DataContext of Speedometer.xaml and notifies whenever a property change by implementing the INotifyPropertyChanged interface. It Connects between Speedometer.xaml and SpeedometerModel.

## Model 
### SpeedometerModel.cs
Implements a Singleton design pattern as it is created once and the same instance of the class is used for receiving data and setting properties in DataModel and connecting to the view via SpeedometerViewModel. It informs in case its properties change by implementing the INotifyPropertyChanged interface.
# UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Metadatauml.png)