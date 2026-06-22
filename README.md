# Google Street View – Landmark Recognition System

## Project Overview

This project implements a **Landmark Recognition System** using Google Street View images. The goal of the system is to automatically identify and classify landmarks from images using **Deep Learning techniques**.

The model is trained on a dataset containing images of different landmarks and their corresponding labels. After training, the system predicts the landmark class of a given input image and shows visually similar images from the predicted class.

---

# Dataset

The dataset used in this project is derived from the **Google Landmark Recognition dataset**.

### Dataset Structure

The dataset contains:

* **Image ID**
* **Landmark ID (Class Label)**
* **Image Path**

Images are stored in a hierarchical folder structure:

```
train/
 ├── 0/
 │   ├── a/
 │   │   ├── b/
 │   │   │   ├── 0ab123.jpg
 │   │   │   ├── 0ab124.jpg
```

Each image belongs to a **specific landmark class**.

---

# Data Preprocessing

The following preprocessing steps were applied:

### 1. Image Loading

Images are read from the dataset path using their image ID.

### 2. Image Resizing

All images are resized to a fixed dimension to make them compatible with the neural network input.

### 3. Normalization

Pixel values are scaled between **0 and 1**.

```
X_train = X_train / 255.0
```

### 4. Label Encoding

Landmark IDs are converted into numerical labels using **LabelEncoder**.

### 5. Data Balancing

To address class imbalance:

* **Undersampling** was applied to reduce dominant classes
* **Oversampling** was applied to increase minority class samples

---

# Model Architecture

A **Convolutional Neural Network (CNN)** is used for landmark recognition.

### Model Layers

The model includes:

* Convolution Layers (Conv2D)
* Max Pooling Layers
* Dropout Layers
* Fully Connected Dense Layers
* Softmax Output Layer

Example structure:

```
Conv2D → ReLU → MaxPooling
Conv2D → ReLU → MaxPooling
Flatten
Dense Layer
Dropout
Softmax Output
```

---

# Training

The model is trained using:

* **Loss Function:** Sparse Categorical Crossentropy
* **Optimizer:** Adam
* **Evaluation Metric:** Accuracy

Example training command:

```
model.fit(
    X_train,
    Y_train,
    validation_data=(X_val, Y_val),
    batch_size=32,
    epochs=10
)
```

---

# Model Evaluation

The trained model is evaluated on validation and test datasets.

Metrics used:

* Accuracy
* Loss
* Validation Accuracy
* Validation Loss

Example evaluation:

```
score = model.evaluate(X_test, Y_test)
print("Test Accuracy:", score[1])
```

---

# Results

The system predicts:

* **Predicted Landmark Class**
* **Confidence Score**
* **Actual Class**

For each test image, the system also displays several images belonging to the predicted landmark class for visual verification.

Example output:

```
Predicted class: 189
Confidence: 1.0
Actual class: 189
```

The results include visual plots showing:

* Training vs Validation Loss
* Training vs Validation Accuracy
* Predicted landmark images

---

# Challenges Faced

Some challenges encountered during the project:

* Large dataset size
* Class imbalance
* Long training time
* Memory limitations

These were addressed using:

* Data balancing techniques
* Image resizing
* Efficient preprocessing

---

# Possible Improvements

Future improvements could include:

* Using **Transfer Learning (ResNet, EfficientNet, MobileNet)**
* Increasing dataset size
* Data augmentation techniques
* Hyperparameter tuning
* Using GPU acceleration for faster training

---

# Requirements

The project requires the following Python libraries:

```
tensorflow
keras
numpy
pandas
matplotlib
scikit-learn
opencv-python
```

Install dependencies using:

```
pip install -r requirements.txt
```

---

# How to Run the Project

1. Clone the repository

```
git clone <repository-link>
```

2. Install dependencies

```
pip install -r requirements.txt
```

3. Prepare dataset paths

4. Run the training script

```
python landmark_recognition.py
```

---

# Output

The system will:

* Train the CNN model
* Evaluate performance
* Predict landmark classes
* Display images of predicted landmarks

---

# Conclusion

This project demonstrates how **deep learning can be used for large-scale landmark recognition** using image classification techniques. The developed system successfully predicts landmark classes and visualizes similar images for verification.

---
