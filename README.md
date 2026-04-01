## ❗ Problem Statement
With the rapid growth of deepfake technology, it has become increasingly difficult to differentiate between real and fake images. This project develops an automated system capable of detecting deepfake images with high accuracy.

---

## 📊 Dataset
This project uses the **140k Real and Fake Faces dataset**.

🔗 https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces

- Total Images: **140,000**
- Real Images: **70,000**
- Fake Images: **70,000**
- Image Size: **256 × 256**
- Format: **JPG**

---

## ⚙️ System Architecture


Input Image
↓
Preprocessing (Resize, Normalize)
↓
CNN Feature Extraction
↓
Fully Connected Layers
↓
Binary Classification (Real/Fake)


---

## 🏗️ Model Architecture

- Convolutional Layers  
- ReLU Activation  
- MaxPooling Layers  
- Flatten Layer  
- Dense Layers  
- Sigmoid Output Layer  


Conv2D(32, (3,3), activation='relu')
MaxPooling2D((2,2))
Conv2D(64, (3,3), activation='relu')
MaxPooling2D((2,2))
Flatten()
Dense(128, activation='relu')
Dense(1, activation='sigmoid')

🧪 Training Details
Loss: Binary Crossentropy
Optimizer: Adam
Accuracy: Metric Used
Epochs: 50

💻 Installation
```python
git clone https://github.com/your-username/deepfake-detection.git
cd deepfake-detection
pip install -r requirements.txt
```

▶️ Usage
```python
Train Model
python train.py
Predict
python predict.py --image path/to/image.jpg
```

📈 Results
Training Accuracy: 95%
Validation Accuracy: 94%
Sample Output
Input Image → FAKE
Confidence → 0.92

🧰 Tech Stack
Python
TensorFlow / Keras
OpenCV
NumPy, Pandas
Matplotlib

📁 Project Structure
```python
Deepfake-Detection/
│── dataset/
│── models/
│── notebooks/
│   └── layered_cnn.ipynb
│── train.py
│── predict.py
│── requirements.txt
│── README.md
```

🚀 Future Work
Use Transfer Learning (ResNet, EfficientNet)
Real-time detection (webcam)
Web app deployment
Video deepfake detection

👥 Contributors
Aashish Pandey ,
Ishaan Verma

📌 License

This project is licensed under the MIT License.
