🧠 Deepfake Image Detection using CNN

A deep learning-based system to detect whether an image is real or fake (deepfake) using a custom Convolutional Neural Network (CNN) architecture.

📌 Table of Contents
Overview
Problem Statement
Dataset
System Architecture
Model Architecture
Installation
Usage
Results
Tech Stack
Project Structure
Future Work
Contributors

📖 Overview

Deepfakes are synthetic media generated using advanced AI techniques such as GANs. This project aims to build a robust CNN-based classifier that can distinguish between real and manipulated facial images by learning subtle visual inconsistencies.

❗ Problem Statement

With the rapid growth of deepfake technology, it has become increasingly difficult to differentiate between real and fake images. This project addresses the challenge by developing an automated system capable of detecting deepfake images with high accuracy.

📊 Dataset

Link- https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces

This project uses the 140k Real and Fake Faces dataset available on Kaggle.

Total Images: 140,000
Real Images: 70,000
Fake Images: 70,000
Image Size: 256 × 256 pixels
Format: JPG

Source: https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces

⚙️ System Architecture
Input Image
     ↓
Preprocessing (Resize, Normalize)
     ↓
CNN Feature Extraction
     ↓
Fully Connected Layers
     ↓
Binary Classification (Real/Fake)

🏗️ Model Architecture

The model is a custom layered CNN consisting of:

Convolutional Layers (feature extraction)
ReLU Activation (non-linearity)
MaxPooling Layers (downsampling)
Flatten Layer
Fully Connected Dense Layers
Sigmoid Output Layer
Example Configuration:
Conv2D(32, (3,3), activation='relu')
MaxPooling2D(pool_size=(2,2))
Conv2D(64, (3,3), activation='relu')
MaxPooling2D(pool_size=(2,2))
Flatten()
Dense(128, activation='relu')
Dense(1, activation='sigmoid')

🧪 Training Details
Loss Function: Binary Crossentropy
Optimizer: Adam
Metrics: Accuracy
Epochs: 50
💻 Installation
1. Clone the repository
git clone https://github.com/your-username/deepfake-detection.git
cd deepfake-detection
2. Install dependencies
pip install -r requirements.txt
▶️ Usage
Run training:
python train.py
Run prediction:
python predict.py --image path/to/image.jpg
📈 Results
Training Accuracy: 95% in 50 epoch
Validation Accuracy: 94% in 50 epoch 
Sample Output:
Input Image → FAKE
Confidence → 0.92

🧰 Tech Stack
Programming Language: Python
Deep Learning: TensorFlow / Keras
Image Processing: OpenCV, PIL
Data Handling: NumPy, Pandas
Visualization: Matplotlib

📁 Project Structure
Deepfake-Detection/
│── dataset/
│── models/
│── notebooks/
│   └── layered_cnn.ipynb
│── train.py
│── predict.py
│── requirements.txt
│── README.md


🚀 Future Work
Improve accuracy using transfer learning (ResNet, EfficientNet)
Real-time detection using webcam
Deploy as a web application
Extend to video deepfake detection


👥 Contributors
Ishaan Verma
Aashish Pandey
📌 License

This project is licensed under the MIT License.
