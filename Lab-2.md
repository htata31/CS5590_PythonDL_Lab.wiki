Python and Deep Learning: Special Topics

Member 1: Harish Tata

Class ID: 37

Member 2: Neeraj Padarthi

Class ID: 30

# Objectives:
1. Implement Linear Regression with any dataset of your choice
* Show the graph in TensorBoard
* Plot the loss and then change the below parameter and report your view of how the result changes in each case
2. Implement Logistic Regression with any dataset of your choice
* Show the graph in TensorBoard
* Plot the loss and then change the below parameter and report your view of how the result changes in each case


# Linear Regression
## Import 
* Import the packages required for doing linear regression like layers, matplotlib, pandas, numpy, tensorboard, etc.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Linear%20Regression/Import%20Statements.PNG)
## Load Dataset and Encode
* Load the dataset and encode the categorical columns.
* Splitting the data using the train_test_split for validation and training data.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Linear%20Regression/LoadDataset_Encode_code.PNG)
## Hyperparameters
* Below are the two different types of hyperparameters applied on the model i.e
1. Learning Rate
1. Epochs
1. Activation Function
1. Optimizer

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Linear%20Regression/Hyperparameters1.PNG)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Linear%20Regression/Hyperparameters2.PNG)
## Model
* Fit the model as follows with loss "Mean Square Error", metrics with metrics.mae and add the tensorboard callback 
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Linear%20Regression/model_code.PNG)
## MAE and Loss
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Linear%20Regression/Mae_Loss.PNG)
## Tensorboard Plot
* Show the graph in TensorBoard.

![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Load_tensorboard_code.PNG)

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Linear%20Regression/Mae_plot.PNG)

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Linear%20Regression/Loss_plot.PNG)


# Logistic Regression
## Import 
* Import the packages required for doing Logistic Regression like layers, matplotlib, pandas, numpy, tensorboard, etc.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Import_Statements.PNG)
## Load Dataset 
* Load the dataset.
* Splitting the data using the train_test_split for validation and training data.
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Load_divide_dataset.PNG)
## Hyperparameters
* Below are the two different types of hyperparameters applied on the model i.e
1. Learning Rate
1. Epochs
1. Activation Function
1. Optimizer

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Hyperparameters1.PNG)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Hyperparameters2.PNG)
# Model1
## Code
* Fit the model as follows with loss "binary cross entropy", metrics with accuracy and add the tensorboard callback.
 
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Model1_code.PNG)
## Accuracy and Loss
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Model1_acc.PNG)
## Tensorboard Plot
* Show the graph in TensorBoard
### Loss
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Loss_plot.PNG)
### Accuracy
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Acc_plot.PNG)
# Model2
## Code
* Fit the model as follows with loss "binary cross entropy", metrics with accuracy and add the tensboard callback 
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Model2_code.PNG)
## Accuracy
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Model2_acc.PNG)
## Tensorboard Plot
* Show the graph in TensorBoard
### Loss
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Loss1_plot.PNG)
### Accuracy
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Acc2_plot.PNG)


# Text Classification with CNN Model 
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

# Text Classification with RNN Model
* Importing the necessary libraries for Implementing the text classification with the RNN model.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/4-1.png) 

* Reading the CSV as the panda's data frame.
* Ensuring the data has no null values present in the dataset

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/4-2.png)

* Performing the process on the dataset.
* Performing the strip function on the columns to make sure that there is no empty space in the data and converting the messages to the lower case.
* Checking the value counts of the data. Seems like we have less spam-related data. So the models which we build should be greater than the null accuracy of the dataset. 

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/4-3.png)

* Converting the text data to the numerical format.
* Used the label encoder method for converting the categorical data to the numerical format. As the Y value over here is in the categorical format.
* For the X values which is message used the Tokenizer API to converting into the numerical format. Basically used fit on text for the message data and converted to a matrix format, considering the value as count of words.   
* Split the data into test and train with test size of 25% of the data set.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/4-4.png)

* Created a simple model function by initializing the sequential model. 
* Added the embedded layer to know the correlation between the words present in the sentence. Max features used is 1000. Used LSTM layer with the number of neurons as 64
* For the final layer, we have to Sigmoid layer to get the categorical data.
* The loss function used is binary_crossentropy and Optimizer is rmsprop
* Called the function, fitted on the train data. Epochs used is 7 and the batch size is 60.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/4-5.png)

* Predicted the data on the unseen observations.
* Evaluating the model performance.
* Used the Sklearn Confusion matrix to know the model Accuracy, Precision, Recall and F1 Score.
* Accuracy we got is 87%. The average Precision score is 100%, the average Recall score is 87% and the average F1 score is 93%. 
* In the business case, we need to have more Recall score. As it is okay if we put the spam data in the main folder while not labeling the correct data as spam. 

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/4-6.png)

# Comparing the results for CNN and RNN on text classification

* Basically, We have taken the SPAM dataset, which is used to classify whether a particular message is Spam or Ham.
* As per this scenario, We need to have more Recall score. As it is okay if we put the spam data in the main folder while not labeling the correct data as spam.
* So both the models resulted in the same accuracy and recall score which 87%.
* Usually, RNN works well when there is more biased on the history data. As these are user-entered free texts the CNN would computer faster and would yield better accuracy.
* CNN model works better for text data when it is noisier and contains a long sentence with a large corpus of data and it is faster to train.
 
# Image Classification With CNN
## Import
* Import the packages required for doing Logistic Regression like layers, matplotlib, pandas, numpy, tensorboard, etc.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Image%20Classification/Import_Statements.PNG)
## Load Dataset 
* Load the cifar 100 dataset.

![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Image%20Classification/Load_Data.PNG)
## Normalize
* Normalize the data set by dividing it with 255 (max RGB - min RGB value)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Image%20Classification/Normalize_code.PNG)
## Encoding
* One hot enoding is done on the target variable as it has 100 classes
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Image%20Classification/One_hot_Encoding_code.PNG)
## Hyperparameters
* Below are the hyperparameters applied on the model i.e
1. Learning Rate
1. Epochs
1. Activation Function
1. Optimizer
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Image%20Classification/Hyperparameters.PNG)
## Model
* Fit the model as follows.
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Image%20Classification/Model_code.PNG)
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Image%20Classification/Model_fit.PNG)
## Accuracy
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Image%20Classification/Accuracy.PNG)