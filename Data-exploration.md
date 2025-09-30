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

# Sensor data over time for many measurements

In many of the cases in our dataset, the measured weight does not match the expected weight that closely. To make a fair comparison between different measurements the expected and measured weight were scaled in such a way that expected_weight = 1. This allows us to compare different measurements. Note that some cases do not have a valid expected_weight.

We compared 500 measurements. 

<img width="567" height="453" alt="plot1" src="https://github.com/user-attachments/assets/adb07912-4424-4647-ad43-f6dfa089ebbd" />

Given above is a plot of all 500 measurements normalized to 1 over time. It is clear that this data is not very insightful, but it does show there is a huge variation within the measurements.

A filter was made to only plot measurements if the measured weight was within a certain percentage of error of the expected weight. This reduces the amount of plots to only include the 'correct' ones. As our data does not include a ground truth this filter could potentially be used to derive a pseudo ground-truth from the raw data itself.

<img width="576" height="453" alt="plot015" src="https://github.com/user-attachments/assets/ddf3d6a1-9a0f-48eb-928d-dd2505ac33b6" />

Given above is a plot of all measurements within 15% of the expected weight. Note that only 171/500 match this criterium.

<img width="576" height="453" alt="plot010" src="https://github.com/user-attachments/assets/1fcc3722-fad2-4eb5-978c-d60d30b58c08" />

Given above is a plot of all measurements within 10% of the expected weight. Note that only 117/500 match this criterium.

<img width="576" height="453" alt="plot005" src="https://github.com/user-attachments/assets/e3ea6fbd-dd1c-4b8d-8e98-b5664a75cb27" />

Given above is a plot of all measurements within 5% of the expected weight. Note that only 64/500 match this criterium.


