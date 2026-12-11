# CNN Model for Image Classification

## 📌 Overview

This project focuses on building a **Convolutional Neural Network (CNN)** using Python and TensorFlow to classify flower images into different categories.

## 🛠️ Tools & Libraries

- Python
- TensorFlow
- NumPy
- Matplotlib

## 📊 Topics Covered

### 1. Dataset Loading & Exploration

- Loading the Flower Photos dataset using TensorFlow.
- Identifying flower categories.
- Exploring and displaying sample images.
- Splitting the dataset into training and validation sets (80:20).

### 2. Image Preprocessing

- Resizing images to 128 × 128 pixels.
- Normalizing pixel values between 0 and 1.
- Applying caching, shuffling, and prefetching for efficient data processing.

### 3. CNN Model Building

- Building a CNN using TensorFlow Keras.
- Implementing convolutional layers with ReLU activation.
- Applying Max Pooling layers.
- Using Flatten and Dense layers.
- Applying Dropout to reduce overfitting.

### 4. Model Compilation & Training

- Using Adam optimizer.
- Applying Sparse Categorical Crossentropy loss function.
- Training the model for 10 epochs.
- Evaluating model performance using accuracy and loss.

### 5. Model Evaluation & Visualization

- Evaluating training and validation performance.
- Visualizing accuracy and loss curves.
- Comparing actual and predicted flower categories.
- Identifying overfitting in the model.

## 📈 Results & Observations

- Training accuracy reached approximately 85–90%.
- Validation accuracy remained around 65–70%.
- The model successfully learned basic flower features such as colors and shapes.
- The difference between training and validation performance indicates overfitting.

## 💡 Future Improvements

- Use Softmax activation in the output layer.
- Apply data augmentation techniques.
- Implement Early Stopping.
- Explore Transfer Learning using MobileNetV2 or ResNet50.

## 🎯 Conclusion

This project provided practical experience in building, training, and evaluating a CNN model for image classification. It helped develop an understanding of deep learning concepts, image preprocessing, model evaluation, and overfitting.

