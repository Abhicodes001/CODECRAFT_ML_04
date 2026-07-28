# 🤖 Hand Gesture Recognition Using Deep Learning

A computer vision application that uses **Convolutional Neural Networks (CNNs)** to identify hand gestures from images and webcam input. The system is built using **PyTorch** for deep learning and **Gradio** for creating an interactive interface.

The project is designed to demonstrate how deep learning can be applied to recognize human hand gestures and provide real-time predictions through a simple web-based interface.

---

## 🎯 Project Overview

Human hand gestures provide a natural way to communicate and interact with digital systems. This project explores the use of deep learning and image classification techniques to automatically recognize different hand gestures.

The application takes an image of a hand as input, processes it through a trained CNN model, and predicts the corresponding gesture class.

The system supports both:

* 📷 Image-based prediction
* 📹 Webcam-based inference

---

## ✨ Key Highlights

* 🧠 Custom CNN model developed using PyTorch
* ✋ Recognition of 10 different hand gesture categories
* 📸 Supports uploaded images
* 🎥 Real-time webcam interaction
* ⚡ Fast inference using a trained model
* 🖥️ Simple interactive Gradio interface
* 🗂️ Training and evaluation scripts included
* 🌑 Designed for grayscale hand gesture images

---

## 🧩 Supported Gestures

The trained model is designed to classify multiple hand gestures, including:

* Palm
* Fist
* OK
* Thumb
* Index
* and other gesture variations

The exact classes depend on the dataset and training configuration used for the model.

---

## 🔄 How the System Works

The overall workflow of the application can be represented as:

```text
          Input Image / Webcam
                  │
                  ▼
          Image Preprocessing
                  │
                  ▼
        Grayscale Conversion
                  │
                  ▼
          Image Resizing
                  │
                  ▼
          CNN Deep Learning Model
                  │
                  ▼
         Feature Extraction
                  │
                  ▼
        Gesture Classification
                  │
                  ▼
          Predicted Gesture
```

The input image is first processed into the format expected by the neural network. The CNN then extracts important visual features and uses them to determine which gesture class best matches the input.

---

## 🏗️ Project Architecture

```text
Hand-Gesture-Recognition/
│
├── app.py
├── model.py
├── train.py
├── evaluate.py
├── requirements.txt
│
├── models/
│   └── best_model.pth
│
└── README.md
```

### `app.py`

Contains the Gradio application and handles user interaction, image input, webcam input, and model predictions.

### `model.py`

Defines the custom PyTorch CNN architecture used for hand gesture classification.

### `train.py`

Responsible for loading the dataset, training the CNN model, and saving the trained weights.

### `evaluate.py`

Evaluates the trained model on the test dataset and provides performance metrics.

### `requirements.txt`

Contains the Python dependencies required to run and train the project.

---

## 🧠 Deep Learning Pipeline

The model follows a standard image classification workflow:

```text
Dataset
   ↓
Image Loading
   ↓
Preprocessing
   ↓
Training / Validation Split
   ↓
CNN Training
   ↓
Model Evaluation
   ↓
Model Weight Saving
   ↓
Inference
```

The CNN learns visual patterns from the training images, such as:

* Hand shape
* Finger positions
* Gesture orientation
* Structural features

After training, the learned weights are used to classify new images.

---

## 📊 Dataset

This project uses the **LeapGestRecog** dataset for training and evaluation.

The dataset contains grayscale images representing various hand gestures and is suitable for developing gesture recognition systems using computer vision and deep learning.

Dataset source:

**LeapGestRecog Dataset — Kaggle**

https://www.kaggle.com/datasets/gti-upm/leapgestrecog

Before training the model, download and extract the dataset locally.

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone <your-github-repo-url>
cd <your-repository-name>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Running the Application

Once the dependencies are installed and the trained model is available, launch the Gradio application:

```bash
python app.py
```

The application will provide a local Gradio interface that can be opened in a web browser.

You can then:

1. Upload an image containing a hand gesture.
2. Capture an image using your webcam.
3. Submit the image for prediction.
4. View the predicted gesture.

---

## 🏋️ Training the Model

To train the CNN model from scratch, first download the LeapGestRecog dataset and place it in an accessible directory.

Then run:

```bash
python train.py --data_dir "path/to/LeapGestRecog" --epochs 10
```

The training process will:

* Load the dataset
* Preprocess the images
* Train the CNN
* Validate model performance
* Save the best-performing model weights

---

## 📈 Model Evaluation

To evaluate the trained model on the dataset, run:

```bash
python evaluate.py --data_dir "path/to/LeapGestRecog"
```

The evaluation process can be used to measure how effectively the model classifies unseen gesture images.

---

## 💾 Model Weights

The trained model file is not included in the repository because of GitHub's file size restrictions.

The application requires the trained weights file:

```text
best_model.pth
```

To obtain the model, you can either:

* Train the model locally using `train.py`.
* Download the trained weights from the project's release or external storage, if provided.

Place the model file in the expected model directory before starting the application.

---

## 🛠️ Technologies Used

| Technology    | Purpose                              |
| ------------- | ------------------------------------ |
| Python        | Core programming language            |
| PyTorch       | Deep learning framework              |
| CNN           | Hand gesture image classification    |
| OpenCV        | Computer vision and image processing |
| Gradio        | Interactive web interface            |
| NumPy         | Numerical operations                 |
| LeapGestRecog | Training dataset                     |

---

## 💡 Potential Applications

Hand gesture recognition can be used as a foundation for several real-world applications, including:

* 🖥️ Touchless computer interaction
* 🏠 Smart home control
* 🎮 Gesture-based gaming
* 🤖 Human-computer interaction
* 🦾 Robotics control
* ♿ Assistive technologies
* 📱 Gesture-based interfaces

---

## 🔮 Future Improvements

The project can be further extended with:

* [ ] Add more gesture classes
* [ ] Improve model accuracy through transfer learning
* [ ] Implement real-time video gesture detection
* [ ] Add gesture-based computer controls
* [ ] Display prediction confidence scores
* [ ] Add model performance visualizations
* [ ] Deploy the application online
* [ ] Optimize the model for mobile and edge devices
* [ ] Add continuous gesture tracking
* [ ] Support multiple hand detection
* [ ] Integrate MediaPipe for advanced hand landmark detection

---

## 📌 Limitations

The current system is primarily designed for classifying individual hand gesture images. Prediction accuracy may vary depending on:

* Lighting conditions
* Hand position
* Background complexity
* Image quality
* Camera resolution
* Similarity between gesture classes

The model's performance is also dependent on the quality and diversity of the training dataset.

---

## 📜 License

This project is available for educational and research purposes. Please check the dataset's original license and terms before redistributing the dataset or using it in commercial applications.

---

## 👨‍💻 Author

Developed as a deep learning and computer vision project to explore **CNN-based image classification and human-computer interaction**.

---

⭐ If you found this project useful, consider giving the repository a star!
