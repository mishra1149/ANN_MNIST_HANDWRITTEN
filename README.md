# MNIST Handwritten Digit Recognition using ANN

## Project Overview

This project uses an Artificial Neural Network (ANN) to recognize
handwritten digits from the MNIST dataset. It is a **multiclass
classification** problem because the model predicts one of multiple
digit classes (0--9).

The dataset was sourced from Kaggle.

## Objective

To train a neural-network model that identifies handwritten digits from
image data.

## Dataset

-   **Source:** Kaggle
-   **Dataset:** MNIST Handwritten Digits
-   **Classes:** Digits 0 to 9




## Technologies and Libraries

-   Python
-   NumPy and Pandas 
-   TensorFlow
-   Keras
-   Matplotlib 
-   Scikit-learn 

## Workflow

1.  Load the handwritten-digit dataset.
2.  Inspect the image data and labels.
3.  Prepare the input data for the neural network.
4.  Split the data into training and testing sets, if applicable.
5.  Build the ANN model.
6.  Compile and train the model.
7.  Evaluate its performance on the test data.

## ANN Concepts Practiced

-   Revisiting Machine Learning fundamentals.
-   Train-test split and input preprocessing.
-   Sequential model construction.
-   Flatten layer for converting image input into a one-dimensional
    representation.
-   Dense layers and activation functions.
-   Model summary: weights, biases, total parameters, and trainable
    parameters.
-   Model compilation using a loss function and optimizer.
-   Training with epochs and validation split.

## Model and Evaluation

-   **Problem type:** Multiclass classification
-   **Model:** Artificial Neural Network (ANN)
-   **Reported accuracy:** **97.91%**
-   **Number of classes:** 10
-   **Train-test split:** \ 0.8 train and 0.2 test
-   **Loss function:** \sparse_categorical_crossentropy
-   **Optimizer:** Adam
-   **Epochs:**  25
-   **Validation split:** 0.2

## Key Learning

This project gave practical experience with image-shaped input data and
multiclass prediction using an ANN. It helped me understand how Flatten
and Dense layers work together and how a network produces predictions
across multiple output classes.

The broader goal was to understand the internal working of ANN models
and build a stronger foundation for learning Forward Propagation and
Backpropagation.




## Future Improvements

-   Experiment with different ANN architectures.
-   Review per-class performance using a confusion matrix.
-   Compare model performance under different preprocessing and training
    settings.
