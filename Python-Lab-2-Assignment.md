# Team members
* Dharani, Muli: CLASS ID: 21
* Teja, Devarapalli: CLASS ID: 12
* Ugandhar Reddy, Singani: CLASS ID:31

Introduction
This report is about python and Deep Learning basic concepts

Objective :
The main objective of this lab assignment is to get handsome experience in Keras library by using neural networks like LSTM, CNN and also machine learning algorithms like Logistic regression and Linear regression.

## Question-1: Sequential model using Keras to implement Linear Regression
**Approach**
Using Boston dataset we have constructed a Keras Sequential Model
Activation functions 'Sigmod','tanh'
The optimizer used are SGD, ADAM
Epoch used 50 to 75
Batch Size 50 to 100.

**Code**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/task1code.JPG)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/task1output.JPG)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/tensorboard.JPG)

**TensorBoard**

**learning rate from 0.1 to 0.5 and observed that loss has been Increased slightly.**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/learning%20rate1.JPG)

**batch size from 70 to 20 and observed that loss has been decreased**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/batchsize1.JPG)

**optimizer from sgd to adam, loss has been increased.**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/optimizer1.JPG)

**activation function from  sigmoid to tanh decreased loss**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/tanh1.JPG)

## Question-2:Implement Logistic Regression

**Approach**
* Using heart dataset.
* We normalized the data before fitting it to model.
* Keras sequential model is created with 3 dense layers with activation function as 'relu' and 'sigmoid'.

**Code**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/code2.JPG)

**Output**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/output2.JPG)

**TensorBoard**

**Changed epoch to 30 from 50. Loss decreased, accuracy Increased**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/epoch2.JPG)

**Changed batch size from 30 to 200. Loss increased and accuracy decreased.**

**Changed activation function from sigmoid to Softmax. The loss increased, accuracy decreased.**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/sigmod2.JPG)

## Question:-3 :Implement the image classification with CNN model.
**Approach**
1. Loaded the training dataset and the validation dataset into the pandas.
2. Created the CNN model and used the softmax activation function.

**code**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/code3.JPG)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/code3.1.JPG)


**Output**

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/Task_3_acc.png)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/Task_3_loss.png)

## Question-4: Implementing text classification on movie reviews dataset using the CNN model.
Approach
1. We have selected train and test data of movie reviews to do text classification using the CNN model.
1. There are two fields in the dataset - {Phrase and Sentiment}, where Phrase is the text and the Sentimentis the target feature contains whether the Phrase is {Positive, negative, neutral etc}.
1. Preprocessing the data:
*  X Features ==> It is tokenized the words with max number of words as 2000. converting each Phrase into a vector with numbers assigned to each word in the Phrase. Next, all the vectors are padded to the same length.
4. Splitting the data
* Splitting the data with 33% as test data and 67% as the train data set.
5. Building the model: Creating the Embedding layer as the input layer with 2000 feature set, input length as the max length of a sentence and 20% of dropouts.
* Using relu activation function in the Convolution layer of single dimension with 32 neurons with 3 one dimension filter. * Adding MaxPooling layer with 2 pool size. 
* Added one more relu activation function Convolution layer with 64 neurons with a feature detector of 3. 
* Adding MaxPooling layer with 2 pool size. 
* Flattening to the single vector. Adding the output layer with the sigmoid activation function as there are only 2 categories (binary Classification).
6. After building the model - running the model with 4 epochs, 40 batch size.
7. Checking the train data accuracy, score, and validation data accuracy, score.

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1_1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1_2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1_3.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1_4.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1_5.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1_6.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1_7.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1_8.PNG)

## Question-5: Implementing text classification on the movie review dataset using the LSTM model.
Approach
1. We have selected train and test data of movie review to do text classification using LSTM model.
1. There are two fields in the dataset - {Phrase and Sentiment}, where Phrase is the text and the category is the target feature contains whether the Phrase is {Positive, negative, neutral etc}.
1. Pre processing the data:
* X Features ==> It is tokenized the words with max number of words as 2000. converting each Phrase into a vector with numbers assigned to each word in the Phrase. Next all the vectors are padded to the same length.
4. Splitting the data
* Splitting the data with 33% as test data and 67% as the train data set.
5. Building the model:
* Creating the Embedding layer as the input layer with 2000 feature set, input length as the max length of a sentence.
* Added Spatial Dropout of one dimension with 0.4
* Adding LSTM layer with 196 as output dimension and recurrent dropout as 0.2.
* Adding the output layer with sigmoid activation function as there are only 2 categories (binary Classification).
* Adding crossentropy as the loss function for deciding whether to back propagate or not and with adam optimizer.
6. Tune the hyperparameters to attain good accuracy 
7. After building the model - running the model with 4 epochs, 40 batch size.
8. Checking the train data accuracy, score, and validation data accuracy, score.
9. Also done with predictions on the Movie reviews

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/3.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/5.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/6.png)

## Question-6: Comparing the results of CNN and LSTM models for test classification.
LSTM shows better results compared to the CNN model in case of text classification with a large set of data whereas in the case of small data set ==> the accuracies and the loss functions are almost the same.
The accuracies are almost near to 70% in the case of the movie review dataset.
The accuracy for CNN is a little bit less on performing the tests with the same dataset.


## Question 7: Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code.

1.Setting dimensions for input, encoder and decoder.

2.Using model to map input to its reconstruction.

3.Using model to map input to its encoded representation.

4.Creating the decoder layer.

5.Compiling the model and training the data set.

6.Introducing noise into the model.

7.Fitting the autoencoder model and plotting the encoding and decoding.

**Source code**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/task7.JPG)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/task7.1.JPG)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/task7.3.JPG)

**Output**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/Figure_1.png)

## Conclusion:
We learned how to apply deep learning concepts and algorithms to analyze and retrieve excellent insights and predictions from data. We gained hands-on experience on how to do the predictions on different datasets using appropriate algorithms.

## Source Code:

https://github.com/DharaniMuli/PythonAndDeepLearning/tree/master/LabAssignments/Lab-2

## Video Link
TASK-1,2,3,7: https://www.youtube.com/watch?v=sIc1t059RH4

TASK-4,5,6: https://youtu.be/98Kls0w-57o