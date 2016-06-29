# Calculate Preview Movement

## public CalculatePreviewMovement(List<Row> fileList, String[] jointsList)
This method will be called when the class CalculatePreviewMovement is created. This method sets up the class to calculate the preview movement. To get the best value of the example movement of each joint you first need to calculate which position is the average position which a joint is in. This will be done in the class `getMovement()`

## public double getMovement()
This method doesn't use any parameters. It does return a Double. This value is the average y position of the wrists in this example. 

First it goes through the list which contains the Row classes. It gets the Y coordinates of the wrists for each frame. It adds up all the coordinates. At the end, this value will be divided by the number of frames in the movement. This way you get the average Y coordinates of the wrists.

When you get the average Y position you sum up the average Y position of the two wrists which will be divided by 2. This way you get the average Y position of the wrists and this is the value which will be returned.

## public void getReps(double averageWristsY)
At the start of the measures the workout isn't started yet. Because you have to walk inside and outside of the camera these coordinates are also included in the file. And you don't want to use these. So it goes through the list of `Rows` and checks the Y coordinates of the wrists. When the wrists are close to the Y coordinates the workout will start and the measures will start too.

It checks the coordinates and when the Y coordinates are moving up the workout is starting. Now it keeps getting the max and min coordinates of each joint and stores them in a separate list. For each repeat the preview movement contains, it keeps doing this. 

## private void calculateMovementPerJoint(List<List<List<Double[]>>> maxMinListRepTotal)
When you got all the max and min values for each repeat and each joint in a list, you want to get the total average movement of each joint in one list. This way you can compare this with the live data.

You get this by using `modulo` for the index it currently is in divided by the number of joints. You extract the min value from the max value and sum up this value with the current value in the new list with index number of the result of the modulo. When you summed up the results you divide them by 2 and get the average movement of the joint. When this method is finished you end up with a `public List<Double[]> maxMinJointTotal` filled with average movement values of the x,y and z position for each joint.