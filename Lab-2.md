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
* Show the graph in TensorBoard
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
## Accuracy and Loss
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Model2_acc.PNG)
## Tensorboard Plot
* Show the graph in TensorBoard
### Loss
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Loss1_plot.PNG)
### Accuracy
![](https://github.com/htata31/CS5590_PythonDL_Lab/blob/master/Lab%202/Documentation/Logistic%20Regression/Acc2_plot.PNG)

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