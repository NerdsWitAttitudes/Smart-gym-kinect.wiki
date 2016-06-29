# Read File Class

## ReadFile(String path)
For the Kinect to work properly, it needs to measure the coordinates of the joints in the preview movement. So before the application loads the average movement of each joint will be calculated. To calculate this, the application needs to read out the file. This will be done by getting the preview movement file.

`String path` is the path to the preview movements file. Each row in this file is a new frame number which holds the coordinates of the saved joints together with the date time and the frame number.

In this class a list will be created which contains another class called `Row`. Each class is one frame in the file. The class Row holds the date time, frame number and a list with `Vector3D`. In each Vector3D will be the x, y and z coordinates of a joint stored.

At the end of the class ReadFile a new class and method will be called. This is `CalculatePreviewMovement(fileList, joints)`. fileList is the list with the Row classes and joints is an array with all the joints which the preview movement stored.