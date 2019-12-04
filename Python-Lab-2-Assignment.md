## Question-4: Implementing text classification on movie reviews dataset using the CNN model.
Approach
1. We have selected spam data to do text classification using the CNN model.
1. There are two fields in the dataset - {Phrase and Sentiment}, where Phrase is the text and the Sentimentis the target feature contains whether the Phrase is {Positive, negative, neutral etc}.
1. Preprocessing the data:
*  X Features ==> It is tokenized the words with max number of words as 2000. converting each Phrase into a vector with numbers assigned to each word in the Phrase. Next, all the vectors are padded to the same length.
1. Splitting the data
* Splitting the data with 33% as test data and 67% as the train data set.
1. Building the model: Creating the Embedding layer as the input layer with 2000 feature set, input length as the max length of a sentence and 20% of dropouts.
* Using relu activation function in the Convolution layer of single dimension with 32 neurons with 3 one dimension filter. * Adding MaxPooling layer with 2 pool size. 
* Added one more relu activation function Convolution layer with 64 neurons with a feature detector of 3. 
* Adding MaxPooling layer with 2 pool size. 
* Flattening to the single vector. Adding the output layer with the sigmoid activation function as there are only 2 categories (binary Classification).
1. After building the model - running the model with 4 epochs, 40 batch size.
1. Checking the train data accuracy, score, and validation data accuracy, score.

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_4/3.PNG)

## Question-5: Implementing text classification on the movie review dataset using the LSTM model.
Approach
1. We have selected spam data to do text classification using LSTM model.
1. There are two fields in the dataset - {Phrase and Sentiment}, where Phrase is the text and the category is the target feature contains whether the Phrase is {Positive, negative, neutral etc}.
1. Pre processing the data:
* X Features ==> It is tokenized the words with max number of words as 2000. converting each Phrase into a vector with numbers assigned to each word in the Phrase. Next all the vectors are padded to the same length.
1. Splitting the data
* Splitting the data with 33% as test data and 67% as the train data set.
1. Building the model:
* Creating the Embedding layer as the input layer with 2000 feature set, input length as the max length of a sentence.
* Added Spatial Dropout of one dimension with 0.4
* Adding LSTM layer with 196 as output dimension and recurrent dropout as 0.2.
* Adding the output layer with sigmoid activation function as there are only 2 categories (binary Classification).
* Adding crossentropy as the loss function for deciding whether to back propagate or not and with adam optimizer.
1. Tune the hyperparameters to attain good accuracy 
1. After building the model - running the model with 4 epochs, 40 batch size.
1. Checking the train data accuracy, score, and validation data accuracy, score.
1. Also done with predictions on the Movie reviews

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/3.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/4.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/PythonAndDeepLearning/master/LabAssignments/Lab-2/Screenshots/Task_5/5.PNG)
