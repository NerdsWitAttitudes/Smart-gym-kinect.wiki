# Save method
## Starting the application
When the application starts, the application calls in de class `MainWindow.xaml.cs` the method `public MainWindow()`. In this method the method `private void Window_Loaded(object sender, EventArgs e)` is called. This method has two different functions.

### SensorColorFrameReady
SensorColorFrameReady is the method used to show on screen the same as the Kinect registers.

### sr.skeletonFrameReady
Sr is a variable refering to the class `SkeletonReady.cs`. In this class the method skeletonFrameReady is called. This method checks if there is a skeleton on screen which he can receive the joints from. If the kinect can collect all the joints, it will call the method `private void writeToFile(List<Vector3D> vectorList)`.
This method writes all the joints each frame to the `.txt` file.
Also the method `private void screenshotSave()` is called. This method saves for each frame a screenshot in a folder. 
These screenshots will be taken for each frame. It can be used to show the user in which frame his movement goes wrong.