# View 
## Player.xaml
A set of options the user can choose to control the simulator view. The options are (from left to right):

* Very Slow - Decrease the playing speed by 50%
* slow - Decrease the playing speed by 25%
* Pause - Pauses the video
* Stop - Revert it to the start
* Play - Plays the video in regular speed
* Fast Forward - Increase the playing speed by 50%

Each button has it's own 'click_event' that activates a function in the player view model to change the speed and time.

The Slider allows the user to control the simulator time.
The Slider uses databinding with VMCurrentLineIndex to control the viewing time.

The time is presented with a label and uses databinding with VMCurrTime property.

![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Player1.png)
# View-Model
## PlayerViewModel.cs

The player view model acts as a DataContext of player.xaml, and sends player.xaml events as functions to the player's model.

# Model 
## PlayerModel.cs

The player model implements 'INotifyPropertyChanged" interface and Singleton Design Pattern. The play model also has a DataModel instance to connect with CurrentLineIndex and NextLine properties. The player model also implements function for each button in player.xaml to control the simulator view.

# UML
![](https://github.com/MatanNoach/FlightInspectionDesktopApp/blob/noamb/Playeruml.png)