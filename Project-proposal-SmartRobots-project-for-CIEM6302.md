# Project proposal SmartRobotics project for CIEM6302 

## Research Question: 
“How can a data-driven binary classifier be designed for a bin-picking system to reliably detect and prevent multi-pick errors in real time, ensuring accurate order fulfillment?” 

 

## Subresearch questions  

“How to derive the weight from the sensor and scale data?” 

“How accurately does the derived sensor-based weight match the expected semi-ground-truth weight?” 

“How does varying the measurement window size affect the performance of the binary classifier (100 ms, 200ms, 300ms, 400ms, 500ms)?” 

“What model is best suited for training with our dataset and expected output?"

“How does our method compares with the already existing method the company uses?” 

 

## Problem Definition
In the logistics warehouses from Smart Robotics, bin-picking robots are tasked with retrieving items from a single-SKU tote and placing them individually into shipping cartons. Errors occur when the robotic gripper unintentionally picks multiple items at once or fails to match the expected order quantity. Such errors lead to financial losses for the shipping company (from over-delivery) or dissatisfaction for customers (from under-delivery). 

The current threshold-based method for detecting incorrect picks is not sufficiently accurate or reliable, they give a lot of false positives. To address this, there is a need for a data-driven binary classification model that can: 

Use real-time load sensor data (raw weight, zero value, expected weight etc). 

Distinguish between correct single picks and incorrect multi-picks. 

Operate within strict time constraints (≤ 500 ms). 

Seamlessly integrate into existing Smart Robotics workflows (Python or C++ implementation). 

By developing such a classifier, the picking system can achieve higher accuracy, reduce production errors, and ensure compliance with warehouse management system requests. 

The approach is important because it offers higher accuracy and reliability compared to simple threshold filters, ensuring more dependable detection. It also enables faster detection by identifying incorrect picks in real time, which helps reduce production errors. Additionally, the availability of large volumes of sensor data, along with the ease of collecting new data, makes this method practical and effective for training robust machine learning models. 

 

## Dataset  

The data provided by Smart Robotics consists of around 3000 measurements of 500ms time series. The dataset includes the following values, sampled at a given frequency. Not all variables available are given below, but the most relevant ones are. 
 
<img width="472" height="316" alt="image" src="https://github.com/user-attachments/assets/ed28e805-0ac9-4473-8ed3-c7d445dd9db7" />

 
## Current planned tech stack (technologies, frameworks, and tools you are planning to use) 
Github and Python 
 
Assumed list of the python packages: 
NumPy → numerical computations, arrays, linear algebra. 
SciPy → scientific computing, optimization, sparse matrices, stats. 
Pandas → data manipulation and analysis, tabular data handling. 
Matplotlib → plotting and visualization. 
Scikit-Learn → lots of classical machine learning algorithms (regression, classification, clustering, preprocessing, pipelines). 
 
 
## Machine Learning Smart Robotics Project Backlog Diary. 
See the resume of the project backlog or the XLSX file.
---
<h2>📝 Backlog Tasks</h2>
<table>
  <tr>
    <th>Date</th>
    <th>Sprint</th>
    <th>Task</th>
    <th>Done When</th>
    <th>Responsible</th>
    <th>Priority</th>
  </tr>
  <tr style="background-color:#FFEBEB;">
    <td>01.Sep</td>
    <td>1</td>
    <td>Choosing the project</td>
    <td>Assigned to a project</td>
    <td>All</td>
    <td>1</td>
  </tr>
  <tr style="background-color:#FFF5CC;">
    <td>03.Sep</td>
    <td>1</td>
    <td>Keep in track of the planning</td>
    <td>Complete backlog</td>
    <td>Fleur</td>
    <td>2</td>
  </tr>
  <tr style="background-color:#E6FFCC;">
    <td>09.Sep</td>
    <td>2</td>
    <td>Getting familiar with the company</td>
    <td>Know what the company does</td>
    <td>All</td>
    <td>3</td>
  </tr>
  <tr style="background-color:#CCF2FF;">
    <td>11.Sep</td>
    <td>2</td>
    <td>Collect the test data</td>
    <td>Test data collected</td>
    <td>Rico</td>
    <td>4</td>
  </tr>
</table>


| Date  | 01.Sep | 03.Sep | 09.Sep | 11.Sep | 16.Sep | 18.Sep |23.Sep |25.Sep | 30.Sep | 02.Oct | 07.Oct | 09.Oct | 14.Oct | 16.Oct | 21.Oct | 23.Oct | 28.Oct | 30.Oct | 04.Nov |
| ------------- | ------------- |
| Week  | 1  | 1  | 2  | 2  | 3  | 3  | 4  | 4  | 5  | 5  | 6  | 6  | 7  | 7  | 8  | 8  | 9  | 9  | 10 |
| Task/Sprint  |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| Choosing the project |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |


https://github.com/ricodejong-tudelft/SmartRoboticsDelft/blob/main/Backlog%20advanced%20data%20science%20.xlsx