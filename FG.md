# Model 
## FGModelImp.cs
Responsible for the communication with the FlightGear app. 

By 
# View-Model 
## FGViewModel.cs
# View 
## MainWindow.xaml 
The MainWindow allows the user to select file paths of FlightGear executable file, playback XML file with settings, and CSV file with flight data to inspect. 
After loading these files, it validates that all paths were provided, and that correct files were received, upon clicking "Start Inspection!".
Then, it loads the InspectorWindow, and invokes a method to start FlightGear through FGViewModel.cs.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/MainWindow.png)
## InspectorWindow.xaml

# UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/FGuml1.png)