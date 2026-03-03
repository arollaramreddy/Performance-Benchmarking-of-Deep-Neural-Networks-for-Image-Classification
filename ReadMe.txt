All the code was coded in ASU SOL.
To run the code we need to run all the cells.
firstly we need to install the tensorflow.
I worked on a project using the MNIST and CIFAR-10 datasets. 
I started by loading the data and splitting it into training and testing sets. 
For the MNIST dataset, I used Logistic Regression with regularization and SVM, while for CIFAR-10, I applied PCA for dimensionality reduction and trained both a Feedforward Neural Network (FNN) and a Convolutional Neural Network (CNN).
To evaluate the models, I performed K-fold cross-validation on the training data, splitting it into K subsets.
I trained the model on K-1 folds and validated it on the remaining fold, repeating this process for all K folds to calculate the validation accuracy. 
Once the model was trained and validated, I tested it on the testing data to obtain the final testing accuracy.

