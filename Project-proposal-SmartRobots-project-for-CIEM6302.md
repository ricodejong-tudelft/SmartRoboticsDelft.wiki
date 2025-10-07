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

## 📌 Sprint Color Legend

<span style="display:inline-block;width:14px;height:14px;background-color:#FFEBEB;border:1px solid #ddd;margin-right:6px;"></span> Sprint 1 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#FFF5CC;border:1px solid #ddd;margin-right:6px;"></span> Sprint 2 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#E6FFCC;border:1px solid #ddd;margin-right:6px;"></span> Sprint 3 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#CCF2FF;border:1px solid #ddd;margin-right:6px;"></span> Sprint 4 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#F3E8FF;border:1px solid #ddd;margin-right:6px;"></span> Sprint 5 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#FFE8F2;border:1px solid #ddd;margin-right:6px;"></span> Sprint 6 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#E8F5FF;border:1px solid #ddd;margin-right:6px;"></span> Sprint 7 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#E9FFE8;border:1px solid #ddd;margin-right:6px;"></span> Sprint 8 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#FFF0D6;border:1px solid #ddd;margin-right:6px;"></span> Sprint 9 &nbsp;&nbsp; <span style="display:inline-block;width:14px;height:14px;background-color:#F0F0F0;border:1px solid #ddd;margin-right:6px;"></span> Sprint 10 &nbsp;&nbsp; 

---
<h2>📅 Timeline by Date</h2>
<table>
  <tr>
  </tr>
  <tr>
  </tr>
</table>

---
<h2>📝 Backlog Tasks</h2>
<table>
  <tr>
    <th style="text-align:left;padding:6px 8px;border:1px solid #ddd;">Task</th>
    <th style="text-align:left;padding:6px 8px;border:1px solid #ddd;">Done When</th>
    <th style="text-align:left;padding:6px 8px;border:1px solid #ddd;">Responsible</th>
    <th style="text-align:left;padding:6px 8px;border:1px solid #ddd;">Priority</th>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Sprint</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Choosing the project</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Keep in track of the planning</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Getting familiar with the company</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Collect the test data</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Visulize the test data</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Formulate the goal of the project</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Formulate the RQ</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Collect the data</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Formulate the data set</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Fromulate the tech stack</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Data processing</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Choose the visualization</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Coding the visualization</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Prepare midterm 1</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">reseach on different ML methodes</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Coding ML</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Validation</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Answer the RQ</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Evaluation</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Clean the code</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Search for data story</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Write and produce data story</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Creating the portfolio</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Create presentation</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
  <tr>
    <td style="padding:6px 8px;border:1px solid #ddd;">Pitch</td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
    <td style="padding:6px 8px;border:1px solid #ddd;"></td>
  </tr>
</table>


https://github.com/ricodejong-tudelft/SmartRoboticsDelft/blob/main/Backlog%20advanced%20data%20science%20.xlsx