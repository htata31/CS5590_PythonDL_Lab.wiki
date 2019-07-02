Python and Deep Learning: Special Topics

Member 1: Harish Tata

Class ID: 37

Member 2: Neeraj Padarthi

Class ID: 30

# Objectives:
1. Create a dictionary with keys as names and values as list of (subjects, marks)in sorted order.
2. Given a string, find the longest substrings without repeating characters along with the length as a tuple
    Input: "pwwkew"
    Output: (wke,3), (kew,3)
3. Write a python program to create a Library Management System.
Prerequisites: 
* Your code should show inheritance at least once
* Your code should have one super call
* Use at least one private data member in your code
* Create instances of all classes and show the relationship between them.

4. Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and after the EDA.

5.  Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features 
* Perform exploratory data analysis on the data set 
* Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives a better result. 

6. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn.
* Report which K is the best using the elbow method.
* Evaluate with silhouette score or other scores relevant for unsupervised approaches (before                          applying clustering clean the data set with the EDA learned in the class)

# Dictionary with keys as names and values
# Code
* Take a list as input
* Create a dict with the help of defaultdict with values data type as list
* Parse the list and store all the values into their respective key
* Now sort the dictionary based on key 
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Tuple/Tuple_code.PNG)
# Output
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Tuple/Tuple_output.PNG)

# Longest substring
# Code
1. Take the string as an input
1. Iterate through every character and make substrings
1. Stop the substring if it gets the repeated character
1. Store each substring in a dictionary with value as its length
1. Append all the dictionary into the list
1. Search for max values in that list
1. Iterate through the list and get only the substrings dictionaries which match with max length
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/SubsString/Substring_code.PNG)
# Output
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/SubsString/Substring_output.PNG)


# Library Management System
# Code
* Below is the class Library i.e parent class
* Which has features(methods) like displaying books, checkout, and check-in the books.
* BookList is a list which stores all the book when the class is called.
* It should be static 
## Library Class (parent)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Library/Library_class.PNG)
## LoanBook Class 
* It is inheriting the parent Library class.
* It features is that lending books from another library
* It uses the super call in it
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Library/Loan_Books.PNG)
## Student Class
* This class also inherits the library class
* It features storing the student information 
* It checks out and check-in the book to the students
* Display the student information
* The phone number has been declared as a private variable
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Library/Student_class.PNG)
## Accessing the classes
* Different use-cases, how the library system works
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Library/Classes_Accesing.PNG)
# Output
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Library/Class_Output1.PNG)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Library/Class_Output2.PNG)

# Multiple Regression

* Importing the necessary libraries for performing the EDA and building the models.
* Reading the CSV as the pandas data frame.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-1.png) 

* Ensuring the datatypes of the column are in the desired format.
* Dropping the serial No column as there is no significant values from this column.
* Checking the column data and shape of the dataframe.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-2.png)

* Renaming the column to desired format.
* Verifying whether the null values present in the data set and we see that there is no null values present in the data set. 
* Dropped values to ensure that there is no NULL data present.


![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-3.png)


* Normalizing the GRE and TOEFL column to ensure that all the column should be given equal importance. As the value of he all the columns will be between 0 to 1.
* Displaying the same.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-4.png)

* Exploring the distribution of the GRE and TOEFL columns to check   where the most of the data present in the respective column range after the normalization of the columns.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-5.png)  

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-6.png)

* Used the SeaBorn pair plot to verify the correlation between the columns. It same the corr() function but it is used to display in the graphs
* We can see that for the target variable GRE and TOEFL are highly correlated to the dependent variable chance.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-7.png)

* Verified the correlation between the Chance vs GRE. We can clearly see that there are highly correlated from seaborn graph.
* Regression fit line is also displayed along with points and clearly says that it is linear in style.
* From the Pearson correlation we can clearly say that it is a significant variable.
* Also used residual plot to ensure that the points which are above the 0 to points below the 0 will sum up to 0.



![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-8.png)     

* Verified the correlation between the Chance vs TOEFL. We can clearly see that there are highly correlated from seaborn graph.
* Regression fit line is also displayed along with points and clearly says that it is linear in style.
* From the Pearson correlation we can clearly say that it is a significant variable.
* Also used residual plot to ensure that the points which are above the 0 to points below the 0 will sum up to 0.

 

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-9.png)

* Verified the correlation between the Chance vs CGPA. We can clearly see that there are highly correlated from seaborn graph.
* Regression fit line is also displayed along with points and clearly says that it is linear in style.
* From the Pearson correlation we can clearly say that it is a significant variable.
* Also used residual plot to ensure that the points which are above the 0 to points below the 0 will sum up to 0.


![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-10.png)

* Multiple Regression with all columns
* X variable are all column expect for the column target which is chance and Y variable only the target variable Chance.
* Split the data into train and test. 30% as the test data.
* Initialized the Linear Regression.
* Fit the model with train data.
* Predicting on the test data and calculating the MSE and R^2

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-11.png)  

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-12.png)  


* After EDA, Multiple Regression with only the most correlated features which are GRE, TOFEL and CGPA 
* X variable are  GRE, TOFEL and CGPA  and Y variable only the target variable Chance.
* Split the data into train and test. 30% as the test data.
* Initialized the Linear Regression.
* Fit the model with train data.
* Predicting on the test data and calculating the MSE and R^2

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-13.png)  

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/4-14.png)  

* Conclusion is after EDA, we have observed improvement in R^2 and slight increase with the MSE

# Naïve Baye’s, SVM and KNN
* Importing the necessary libraries for performing the EDA and building the models.
* Reading the CSV as the pandas data frame.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-1.PNG) 


* Ensuring the datatypes of the column are in the desired format.
* Checking the column data and shape of the dataframe.
* Verifying whether the null values present in the data set and we see that there is no null values present in the data set. 


![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-2.PNG)

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-3.PNG)


* Collecting the object data type columns and checking whether the columns are empty or not.
* As the missing values are very less. We can simply remove the data and operation perfomred is replacing with null, using dropna for removing the same 

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-5.PNG)

* Collecting the object data type columns and seeing the distinct data present for the same
* Dropping the customer ID column as there is no significant value where the model can learn from it.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-4.PNG)


* visualizing the data ratio between the churn vs non-churn
* taking the numerical values and checking the correlation between them 
* dropping the total charges column as it is higly correlated tot he monthly charges column. Having 2 columns which are euqally correlated causes issue.
* also verifing the same wioth other columns.   

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-6.PNG)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-7.PNG)



* Converting the categoricial data to the numerical format by using the get dummies method which has unique values 0 and 1.
* deleting the insignificant values such as 'MultipleLines_No phone service','OnlineSecurity_No internet service','OnlineBackup_No internet service','DeviceProtection_No internet service','TechSupport_No internet service','StreamingTV_No internet service','StreamingMovies_No internet service'
* As the same values are tracked in other columns wwhere the internet service is No, thwe above columns are always has the same value which is No.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-8.PNG)

* Normalizing the DF columns to ensure that all the column should be given equal importance. As the value of he all the columns will be between 0 to 1.
* Displaying the same.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-9.PNG)

* Used the FRE method to identify the most siginificant columns for the target variable  
* ranked on the siginificant value

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-10.PNG)

* Splitting the data into train and test(30% of the data)
* Features are top 25 columns from RFE method
* visualizing the test and train data after splitting the data 

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-11.PNG)

 
* Initialized the KNN Model
* Fit the model with train data.
* Perfomed cross validation to find the best k value which gives better accuracy. Here we see that K value of 15 has the best accuracy.
* Predicting on the test data and calculating the Accuracy and confusion Matrix


![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-12.PNG)

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-13.PNG)


* Initialized the SVM Model
* Fit the model with train data.
* Perfomed grid search to find the best hyper tuning parameters which gives better accuracy. below are hypermeters used to train the model.
* Predicting on the test data and calculating the Accuracy and confusion Matrix

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-14.PNG)

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-15.PNG)


* Initialized the Naive Bayes Model
* Fit the model with train data.
* Predicting on the test data and calculating the Accuracy and confusion Matrix

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Svm%20Navie/5-16.PNG)


* Conclusion SVM has given the better accuracy.

# K-means
1. Import the required libraries like seaborn, pandas, matplotlib, kmeans, pathlib
1. Load the data set into a data frame with the help of path lib.
1. For better information print the tenure counts
1. Now find the null counts in the data set.
1. After printing the null counts we will get to know that any null values present.
1. Replace it with the mean of the respective feature if it present but in this dataset it is not available so this step is skipped.
1. Divide the data set into train and test.
1. Now with the elbow method, we will find the optimal number of cluster
1. As you can see the plot, 2 is the optimal number of clusters.
1. Now calculate the silhouette_score for 2 clusters by doing KMeans for 2 clusters.
1. Apply PCA on the data.
1. For the results obtained from PCA, check if the score is improving or not.
# Code
### Imports
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Imports_code.PNG)
### Import the Data to to data frame
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/data_code.PNG)
### Elbow Code
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Elbow_code.PNG)
## Kmeans code
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Kmeans_code.PNG)
### Standardization
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Standardization_code.PNG)
### Kmeans after PCA
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/kmeans_afterPCA_code.PNG)

# Output
### Private column counts
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Valuecounts.PNG)
### Null counts
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Nullcounts.PNG)
## Elbow Graph
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/ElbowGraph.PNG)
### Clustering
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Clustering.PNG)
### Scores before and after PCA
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Score_Before_PCA.PNG)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab1/Documentation/Clustering/Score_After_PCA.PNG)

### Conclusion
1. From Elbow method we got to know that the optimal number of clusters is "2"
1. There are no null values so replacing with mean is not required
1. After standardization the Score is not improving much so without it we can do PCA and it fetched good result.
1. The score is improved from 55 to 59 percent after applying PCA with 2 dimensions.

