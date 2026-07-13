# Assignment Report: Artificial Neural Network (ANN) and Convolutional Neural Network (CNN)

## 1. Title

Digit Classification using Artificial Neural Network (ANN) and Image Classification using Convolutional Neural Network (CNN)

---

## 2. Problem Statement

The objective of this assignment is to build and evaluate deep learning models for image classification tasks.

* ANN is used to classify handwritten digits from the MNIST dataset.
* CNN is used to classify color images from the CIFAR-10 dataset.

---

## 3. Dataset Description

### MNIST Dataset

* Total Training Images: 60,000
* Total Testing Images: 10,000
* Image Size: 28 × 28 pixels
* Classes: Digits 0–9

### CIFAR-10 Dataset

* Total Training Images: 50,000
* Total Testing Images: 10,000
* Image Size: 32 × 32 × 3 pixels
* Classes: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck

---

## 4. Data Preprocessing Steps

1. Loaded the datasets using TensorFlow.
2. Visualized sample images.
3. Normalized pixel values by dividing by 255.
4. Split data into training and testing sets.
5. Used validation data during model training.

---

## 5. Exploratory Data Analysis

* Displayed sample images from both datasets.
* Verified image dimensions and class labels.
* Observed that MNIST contains grayscale digit images while CIFAR-10 contains colored object images.

---

## 6. Model Used

### ANN Model (MNIST)

Architecture:

* Flatten Layer
* Dense Layer (128 neurons, ReLU)
* Dense Layer (64 neurons, ReLU)
* Output Layer (10 neurons, Softmax)

### CNN Model (CIFAR-10)

Architecture:

* Conv2D (32 filters, ReLU)
* MaxPooling2D
* Conv2D (64 filters, ReLU)
* MaxPooling2D
* Flatten Layer
* Dense Layer (128 neurons, ReLU)
* Output Layer (10 neurons, Softmax)

---

## 7. Training Process

### ANN

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Epochs: 10
* Batch Size: 32

### CNN

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Epochs: 10
* Batch Size: 64

Training and validation accuracy/loss graphs were generated during model training.

---

## 8. Evaluation Metrics and Results

### ANN (MNIST)

| Metric        | Value  |
| ------------- | ------ |
| Test Accuracy | 97.59% |
| Test Loss     | 0.0967 |

Observations:

* The model achieved high accuracy on handwritten digit classification.
* Most digits were classified correctly.
* Precision, Recall and F1-Score were approximately 0.98 for most classes.

### CNN (CIFAR-10)

| Metric        | Value  |
| ------------- | ------ |
| Test Accuracy | 68.88% |
| Test Loss     | 0.9549 |

Observations:

* CNN successfully learned image features using convolution layers.
* Classes such as Automobile, Ship and Truck achieved better performance.
* Classes like Cat and Dog were comparatively harder to classify.

---

## 9. Conclusion

In this assignment, ANN and CNN models were implemented for image classification tasks.

The ANN model performed very well on the MNIST dataset and achieved 97.59% test accuracy. The CNN model achieved 68.88% test accuracy on the CIFAR-10 dataset and successfully classified different object categories.

This assignment helped in understanding:

* Data preprocessing
* Neural network architecture
* Model training
* Performance evaluation
* Image classification using deep learning

---

## 10. References

1. TensorFlow Documentation
   https://www.tensorflow.org

2. MNIST Dataset
   https://keras.io/api/datasets/mnist/

3. CIFAR-10 Dataset
   https://keras.io/api/datasets/cifar10/

4. Scikit-Learn Documentation
   https://scikit-learn.org
