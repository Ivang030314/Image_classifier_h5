# pibble-creations

# Image Classification

This is an image classification project developed using Python, TensorFlow, Keras, and OpenCV. It uses a Convolutional Neural Network (CNN) to learn from images and identify different categories, such as cats and dogs. The model is trained on a custom dataset and can classify new images based on the patterns and features it has learned during training.

## Features

The project implements a custom CNN architecture designed to recognise image features and classify them into different categories. It supports both binary and categorical classification, allowing it to work with two or multiple classes. Images are resized to 128 × 128 pixels and normalised to improve consistency during training. Data augmentation is also used to increase dataset variety and improve generalisation.

To reduce overfitting, the model incorporates Batch Normalisation and Dropout layers. Early Stopping is used to prevent unnecessary training, while the best-performing model is saved automatically. The project also generates graphical representations of training accuracy and loss, allowing performance to be evaluated. When making predictions, the model provides a confidence score alongside the predicted class. Image integrity checks are included to detect missing or corrupted images before processing.

## Technologies

The project is built using Python, TensorFlow and Keras for developing and training the neural network. OpenCV and Pillow (PIL) are used for image processing and validation, while Matplotlib is used to visualise training performance through accuracy and loss graphs.

## Project Structure

The project contains a `dataset/` directory organised into separate folders for each image class. Each folder contains the images used to train and validate the model. The main Python script, `main9.py`, contains the training and prediction functionality, while `image_classifier.h5` stores the trained model. The `README.md` file documents the project and its usage.

## Installation

To run the project, the required Python libraries must first be installed using pip:

```bash
pip install tensorflow opencv-python pillow matplotlib scipy
```

Once the dependencies are installed and the dataset is properly organised, the training script can be executed to begin training the CNN.

you
