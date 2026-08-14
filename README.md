# CNN from Scratch on MNIST 🧠
**Author: Chitransh Gangwar**

--

A Python implementation of a Convolutional Neural Network (CNN) built from scratch to classify handwritten digits from the **MNIST** dataset.

---

## 📌 Project Overview
This is my first repository! The primary goal of this project is to build a CNN model from scratch and achieve over **95% test accuracy** on the MNIST dataset.

### Key Goals:
* **Understand Fundamentals:** Implement core CNN components (Convolution, ReLU, Pooling, Fully Connected layers).
* **Data Processing:** Normalize and preprocess $28 \times 28$ grayscale digit images.
* **Model Training:** Train and evaluate the network, tracking loss and accuracy curves.
* **Performance Benchmark:** Target an accuracy exceeding 95%.

---

## 📊 Dataset: MNIST
The [MNIST dataset](http://yann.lecun.com/exdb/mnist/) consists of 70,000 grayscale images of handwritten digits (0–9):
* **Training set:** 60,000 images
* **Test set:** 10,000 images
* **Image dimensions:** $28 \times 28$ pixels (1 channel)

---

## 🏗️ Model Architecture

The model follows a classic Convolutional Neural Network structure:

1. **Input Layer:** $28 \times 28 \times 1$ image
2. **Convolution Layer:** Feature extraction using filters + ReLU activation
3. **Pooling Layer:** Max pooling for spatial downsampling
4. **Fully Connected (Dense) Layer:** Classification output across 10 classes (digits 0–9)

---

## 🛠️ Setup & Installation

Clone the repository and install the dependencies:

```bash
git clone [https://github.com/Chitransh108-coc/Cnn_Mnist.git](https://github.com/Chitransh108-coc/Cnn_Mnist.git)
cd Cnn_Mnist
pip install -r requirements.txt
