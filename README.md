# CNN Image Classification on CIFAR-10

## 📌 Project Overview
This project demonstrates a **Convolutional Neural Network (CNN)** for **image classification** using the **CIFAR-10 dataset**.  
The CIFAR-10 dataset contains 60,000 32x32 color images in **10 classes** (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck), with 6,000 images per class.  

The model is implemented in **TensorFlow/Keras** and trained in **Google Colab**. This project covers:  
- Data preprocessing & normalization  
- CNN architecture design  
- Model training and validation  
- Accuracy/loss plotting  
- Confusion matrix visualization  
- Display of predicted output images with true vs predicted labels  

---

## 📊 Model Architecture

The CNN model consists of:

1. **Convolutional Layers** with ReLU activation  
2. **MaxPooling Layers** for downsampling  
3. **Flatten Layer**  
4. **Fully Connected Dense Layer**  
5. **Output Layer** with Softmax activation for 10 classes  

---

## 🛠 Features
- Training and validation performance visualization (accuracy and loss curves)  
- Confusion matrix for test set evaluation  
- Random test image predictions with color-coded labels  
