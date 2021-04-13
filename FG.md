# View 
## MainWindow.xaml 
The MainWindow is responsible for receiving and validating files from the user, and initializing FlightGear and the InspectorWindow.

The MainWindow allows the user to select file paths of FlightGear executable file, playback XML file with settings, and CSV file with flight data to inspect. 
After loading these files, it validates that all paths were provided, and that correct files were received, upon clicking "Start Inspection!".
Then, it loads the LoadingWindow, and invokes a method to start FlightGear through FGViewModel.cs.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/MainWindow1.png)
## LoadingWindow.xaml 
The LoadingWindow is showing a .gif of loading, while flightGear is loaded.
After flightGear is up - it loads the InspectorWindow.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/loading.png)

## InspectorWindow.xaml
InspectorWindow presents all controls (or: "views") of the components of the product. Further information regarding each UserControl can be found in the View section of each component.

When the user chooses to close the window, it invokes a disconnect() request through FGViewModel to close connections with FlightGear.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/inspector.png)
# View-Model 
## FGViewModel.cs
Sends file paths which were received from MainWindow.xaml to FGModelImp.cs in order to start up FlightGear and set a connection between the inspector and the program.

If the user chooses to close the InspectorWindow, it sends FGModelImp.cs a request to disconnect.
# Model 
## FGModelImp.cs
Responsible for the communication with the FlightGear app. 

After receiving necessary information from FGViewModel, it starts up FlightGear using certain settings.
Then, connects to FlightGear using a telnetClient, which opens a socket with FlightGear. It waits for a signal from the telnetClient, telling when the scenery was loaded, indicating the aircraft is ready to receive flight data.
It then starts to sent flight data to FlightGear in the selected PlaySpeed, and saves parsed data in designated properties of different components.

When it gets a disconnect request from FGViewModel, it stops sending data to FlightGear, and invokes socket closure through the telnetClient. It then kills the FlightGear process.

# UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/FGuml1.png)