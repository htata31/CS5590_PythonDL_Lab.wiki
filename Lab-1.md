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
# Code
# Output

# Naïve Baye’s, SVM and KNN
# Code
# Output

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

