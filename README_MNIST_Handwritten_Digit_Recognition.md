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
-   **Dataset link:** \[Add your Kaggle dataset URL\]

> Confirm the exact Kaggle dataset version and file names used in your
> notebook.

## Technologies and Libraries

-   Python
-   NumPy and Pandas (if used)
-   TensorFlow
-   Keras
-   Matplotlib (if used)
-   Scikit-learn (if used)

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
-   **Train-test split:** \[Add the exact split, if used\]
-   **Loss function:** \[Add the loss used\]
-   **Optimizer:** \[Add the optimizer used\]
-   **Epochs:** \[Add the number of epochs\]
-   **Validation split:** \[Add the value used\]

## Key Learning

This project gave practical experience with image-shaped input data and
multiclass prediction using an ANN. It helped me understand how Flatten
and Dense layers work together and how a network produces predictions
across multiple output classes.

The broader goal was to understand the internal working of ANN models
and build a stronger foundation for learning Forward Propagation and
Backpropagation.

## How to Run

1.  Clone or download this repository.
2.  Open the notebook (`.ipynb`) in Jupyter Notebook, Google Colab, or
    Kaggle.
3.  Download the dataset from the Kaggle link above and place it in the
    path expected by the notebook.
4.  Run the notebook cells in order.

## Repository Contents

-   `notebook.ipynb` --- project notebook
-   `dataset.csv` or image data files --- dataset files, if
    redistribution is permitted
-   `README.md` --- project documentation

## Dataset License

Check the original Kaggle dataset's license and terms before including
dataset files in this repository.

## Future Improvements

-   Experiment with different ANN architectures.
-   Review per-class performance using a confusion matrix.
-   Compare model performance under different preprocessing and training
    settings.
