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