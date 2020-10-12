# Pre-Exam (Covid Data Analysis)

## Team Members (Team#5):
Neha Navgale

Andrew Poitras

Krishnapriya Akula

Christian Barlow

Jayadeep Kumar Reddy Singareddi

## Neha Navgale
### _Task 1: Implement MapReduce algorithm for finding total cases in each state and run the MapReduce job on Apache Hadoop.._
Approach:
The dataset is in csv format and contains data of cases, deaths on each date in each state. 

In map phase, we will look only for new cases and will sort and Group them based on state and discard other details and finally reduce them to get the total cases of each state.

Workflow:
1. Uploaded dataset on hadoop
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/upload_hdfs.png)

2. Hue output of data
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/Hue_uploded_output.png)

3. Wrote MapReduce program to count the total number of cases in each state, generated the jar and executed below command to generate the output.
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/stateCase_cmd.png)

4. Visualize the output in Hue
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/stateCase_output.png)

### _Task 2: Find total number of deaths in each state of USA._
Steps Performed:
1. Wrote MapReduce program to count the total number of deaths in each state, generated the jar and executed below command to generate the output.
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/stateDeathCount_cmd.png)

2. Visualize the output in Hue
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/stateDeathCount_output.png)

### _Task 3: Find the count of highest single day case and the state._
Steps Performed:
1. Created hive table and loaded the dataset in table
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/hive_covid_table.png)

2. Executed below query on table to generate the single day highest case and state.
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/single_day_highest.png)

### _Task 4: Find the states where number of cases are higher in october._
Steps Performed:
1. Executed below query on table to generate the output.
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/Max_Cases_oct.png)

### _Task 5: Find the death rate for each state and identify the state where death rate is higher_
Steps Performed:
1. Executed below query on table to generate the output.
![](https://github.com/NehaNavgale/Covid_Data_Analysis/blob/master/Images/death_rate.png)

## _Andrew Poitras_
## _Krishnapriya Akula_
## _Christian Barlow_
## _Jayadeep Kumar Reddy Singareddi_