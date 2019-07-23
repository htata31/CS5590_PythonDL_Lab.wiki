## Text Classification with CNN Model 
* Importing the necessary libraries for Implementing the text classification with the CNN model.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/3-1.png) 

* Reading the CSV as the panda's data frame.
* Ensuring the data has no null values present in the dataset

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/3-2.png)

* Performing the process on the dataset.
* Performing the strip function on the columns to make sure that there is no empty space in the data and converting the messages to the lower case.
* Checking the value counts of the data. Seems like we have less spam-related data. So the models which we build should be greater than the null accuracy of the dataset. 

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/3-3.png)


* Converting the text data to the numerical format.
* Used the label encoder method for converting the categorical data to the numerical format. As the Y value over here is in the categorical format.
* For the X values which is message used the Tokenizer API to converting into the numerical format. Basically used fit on text for the message data and converted to a matrix format, considering the value as count of words.   

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/3-4.png)

* Split the data into test and train with test size of 25% of the data set.
* Created a simple model function by initializing the sequential model. 
* Added the embedded layer to know the correlation between the words present in the sentence. Max features used is 1000. Used CONV1D layer as it the text data which is not of 2-dimensional data.
* Performed the default max-pooling layer and dense layer of 256 neurons. Activation used in RELU function.
* For the final layer, we have to Sigmoid layer to get the categorical data.
* The loss function used is categorical_crossentropy and LR is 0.01
* Called the function, fitted on the train data. Epochs used is 3 and batch size is 32.
* Printed the model summary

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/3-5.png)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/3-6.png)

* Predicted the data on the unseen observations.
* Evaluating the model performance.
* Used the Sklearn Confusion matrix to know the model Accuracy, Precision, Recall and F1 Score.
* Accuracy we got is 87%. The average Precision score is 100%, the average Recall score is 87% and the average F1 score is 93%. 
* In the business case, we need to have more Recall score. As it is okay if we put the spam data in the main folder while not labeling the correct data as spam. 

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/3-7.png)
