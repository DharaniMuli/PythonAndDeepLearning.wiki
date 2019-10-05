# Team members
* Dharani Muli CLASS ID: 21
* Teja Devarapalli CLASS ID: 12


# Introduction
This report is about python and machine learning basic concepts

# Objective
The main objective of this lab assignment is to get experienced with some of the concepts in python like lists, tuples, sets, dictionaries, performing various string operations and OOPS concepts. This lab work also contains the application of some of the machine learning algorithms like Navie Bayes, SVM, KNN, Multiple regression and K-Means clustering.


## Problem-1: Finding longest substring without repeating characters
### Approach
* Given an input string
* Initially I find the length of the given string which helps me to traverse through the string till its length reaches.
* I created a dictionary and by iterating, I am checking whether a particular character is in my dic or not. If not I am pushing it to the dictionary and assigned with value 1 and storing length temporarily. 
* If I find the character in my dic, then flushing out my dic and checking my temporary length is greater than max length. If temlenght>maxlength then I am replacing max length with temp length or else no change in the max length
* In this way I can find the longest substring without repeating characters
### Workflow
![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-1/PythonLab-1/Screenshots/Task_1/Code.PNG)
### Output

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-1/PythonLab-1/Screenshots/Task_1/Output.PNG)

## Problem-2: Creating a dictionary with key as names and values as a list of (subjects, marks) in sorted order
### Approach
* The input is given in the program itself ( input --> list of tuples )
* Initializing a dictionary with list elements as values.
* Storing the values of the list into a dictionary with key as name and (subject, marks) tuple as the value in the list.
* Each value in dict_values is a list of tuples. Sorting the list based on the name field in the tuple and storing them in another dict (sorted_dict)
* Displaying the dictionary after sorting based on name and dumping the value in the JSON format with 4 as indentation.
### Workflow
![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-1/PythonLab-1/Screenshots/Task_2/Code.PNG)

### Output
![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-1/PythonLab-1/Screenshots/Task_2/Output.PNG)

## Problem - 3: Library Management System using Python programming
### Approach
My Library system contains 3 below components:
1. List all the available books
2. Request for Book
3. Return Book
To implement this I have considered

### Workflow


### Output

## Problem - 5: Comparing Different Classifications algorithms accuracy
### Approach
Importing all required libraries
Loading telecom customer details dataset using pandas library
Replacing empty values in the Total Charges column with the NaN value and then dropping the fields with NaN value.
dropping Customer ID column which is not necessary for classification as it a random number.
Finding the correlation of each feature with other all features and plotting the heat map graph which shows the correlation with different shades of colors
dropping all the columns which are having very less correlation
converting all object datatypes ( categorical) to the numerical data type.
Based on RFE feature selection ranking splitting the dataset into train and test dataset.
Applying 3 different models and training the models with X_train and Y-train datasets.
predicting the ouput y_predict for all 3 models.
Using the y_predict and y_test data -> calculating the accuracy score provided by the metric sklearn library.
After evaluating the scores -> kNN has 0.7 accuracy
SVM linear has 1 accuracy score.
where as naive bayes classification has 1 accuracy score.
### Workflow


### Output
 


## Problem - 6 : Comparing Different clustering alogirithms accuracy
### Approach
Importing all required libraries
Loading College details dataset using pandas library
Splitting the features/columns based on indexes
printing the null values in the dataset for any column
replacing the null values with the mean value
Splitting the dataset and Applying the K means clustering on the dataset.
predicting the test data using the build/trained model.
Using the predicted score finding the Silhoutte score where it was 0.59 score.
elbow method shows that k=2 value is the number of cluster from the elbow graph.



## Problem - 8 : Multiple Regression
### Approach
Boston dataset is chosen from pandas
Data is checked for the null values. If there are any null values then they will be replaced by mean. In this data set there are no null values.
Finding the correlation between the target class MEDV and features. Most correlated features are used and remaining all features are dropped.
Splitting the data into training and test data using train_test_split
Creating the regression model and training it by providing the train data
Predicting the target class. In multiple regression, model evaluation is performed by using Mean square error and r2_score
Calculating the Mean Square Error and R2 score
A multiple regression model is evaluated as good if its Mean Square Error is low and R2_score is high. What we observed from this program is before performing EDA Mean Square Error is high and R2 score is low. After performing EDA, Mean Square Error is low and R2_score is high.
### Workflow


### Output


