# View 
## Steering.xaml
Shows the current state of the steering gear. It is built of a joystick, while the X axis represents Aileron data and the Y axis represents Elevator data. The horizontal bar represents Rudder data, and the vertical bar represents Throttle data.

The joystick movement is related to the VMAileron & VMElevator properties of SteeringViewModel, using data binding and an IValueConverter class to move the joystick in reasonable and noticeable movements.

The sliders' movement is related to the VMRudder & VMThrottle properties of SteeringViewModel, using data binding.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Steering.png)
# View-Model 
## SteeringViewModel.cs
Acts as the DataContext of Steering.xaml and notifies whenever a property change by implementing the INotifyPropertyChanged interface. It Connects between Steering.xaml and SteeringModel.
# Model 
## SteeringModel.cs
Implements a Singleton design pattern as it is created once and the same instance of the class is used for receiving data and setting properties in DataModel and connecting to the view via SteeringViewModel. It informs in case its properties change by implementing the INotifyPropertyChanged interface.

# UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Steeringuml.png)