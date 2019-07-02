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