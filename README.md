### MNIST Handwritten Digit Classifier — Deep Neural Network
A feedforward Neural Network built in TensorFlow/Keras to classify handwritten digits from the MNIST dataset.
Results

Training Accuracy: 98.92%
Test Accuracy: 96.35%
Validated via confusion matrix heatmap

### Model Architecture

Input: 28×28 grayscale images (784 features)
Flatten → Dense(128, ReLU) → Dense(64, ReLU) → Dense(10, Softmax)
Loss: Sparse Categorical Cross-Entropy
Optimiser: Adam
Epochs: 10

### Features

Full training pipeline from scratch
Real-time predictive system — takes any handwritten digit image, preprocesses it (grayscale conversion, resize to 28×28, normalisation) and outputs the correct classification
Confusion matrix visualisation for per-class evaluation

### Tech Stack
Python, TensorFlow, Keras, NumPy, Matplotlib

### Dataset
MNIST — 60,000 training images, 10,000 test images across 10 digit classes (0–9)
