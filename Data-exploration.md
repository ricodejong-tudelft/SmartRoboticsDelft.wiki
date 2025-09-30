Using the provided data from SmartRobotics several aspects were investigated in order to gain insights of our data and to help us in picking the right model.

# Scatterplots

<img width="691" height="547" alt="image" src="https://github.com/user-attachments/assets/a698b234-b483-4ee8-8c79-ddcc7ee83b95" />

The figure shows the relationship between the expected weight and the average weight from the sensor of the robot arm during the pick operation. As we can see, there is a lot of correlation between the two, which means the scale on the robot arm weighs the packages correctly. Some outliers are visible still, which might be wrong incorrectly picked items or an issue with the sensor 

<img width="1214" height="505" alt="image" src="https://github.com/user-attachments/assets/61dff92b-9b14-4f32-9d65-7d7cd48d2224" />
<img width="1214" height="505" alt="image" src="https://github.com/user-attachments/assets/4c87e1ff-e3cb-453d-9707-8da3f3011531" />

The two figures above show specific expected and measured weights for different pick operations. The red dots represent the expected weight, and the blue dots the measured weight. The measurments on the x-axis are sorted by time. As we can see the scale sometimes consistenly over- or underestimate the weight for multiple picks in a row. This could potentially mean that the scale has not been callibrated correctly or other causes.

# Sensor data over time

<img width="576" height="453" alt="image" src="https://github.com/user-attachments/assets/193c0c02-aa7f-414a-9f61-483d087f6fa3" />

Given above is a plot of a measurement from the sensor versus the expected weight of a random operation as per example. We can see that the sensor data stabalizes to the expected weight over time. 


In many of the cases in our dataset, the measured weight does not match the expected weight that closely. To make a fair comparison between different measurements the expected and measured weight were scaled in such a way that expected_weight = 0. This allows us to compare different measurements.

Wwe
