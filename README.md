# CIFAR Object Recognition using ResNet50

## Project Overview

This project implements an Image Classification model using Transfer Learning with ResNet50 on the CIFAR dataset. The objective is to classify images into predefined object categories using a deep Convolutional Neural Network.

The notebook demonstrates data preprocessing, model building, training, evaluation, and performance visualization using TensorFlow and Keras.

---

## Dataset

The project uses the CIFAR dataset which consists of 60,000 32x32 color images divided into 10 classes.

### Classes

- Airplane  
- Automobile  
- Bird  
- Cat  
- Deer  
- Dog  
- Frog  
- Horse  
- Ship  
- Truck  

- Training samples: 50,000  
- Testing samples: 10,000  

---

## Model Architecture

The model uses:

- Pretrained ResNet50 as the convolutional base  
- ImageNet weights  
- Global Average Pooling layer  
- Fully connected Dense layers  
- ReLU activation  
- Softmax output layer for multi-class classification  

### Why ResNet50?

ResNet50 uses residual connections that help solve the vanishing gradient problem in deep neural networks, enabling training of very deep architectures effectively.

---

## Technologies Used

- Python  
- TensorFlow  
- Keras  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## Project Workflow

1. Import Libraries  
2. Load CIFAR Dataset  
3. Data Normalization and Preprocessing  
4. Resize Images for ResNet50 input  
5. Load Pretrained ResNet50  
6. Add Custom Classification Head  
7. Compile Model  
8. Train Model  
9. Evaluate Performance  
10. Plot Accuracy and Loss Curves  

---

## Model Compilation

- Optimizer: Adam  
- Loss Function: Categorical Crossentropy  
- Evaluation Metric: Accuracy  

---

## Training Details

- Transfer learning approach  
- Base model initially frozen  
- Custom classifier trained  
- Optional fine-tuning performed  

---

## Results

The model achieves strong classification performance using pretrained ImageNet weights.

Evaluation includes:

- Test Accuracy  
- Confusion Matrix  
- Training and Validation Accuracy  
- Training and Validation Loss  

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
```

### 2. Install dependencies

```bash
pip install tensorflow numpy matplotlib scikit-learn
```

### 3. Run the notebook

```bash
jupyter notebook 12_CIFAR_Obj_Recognition_using_ResNet50.ipynb
```

---

## Future Improvements

- Apply Data Augmentation  
- Hyperparameter tuning  
- Learning rate scheduling  
- Experiment with EfficientNet or other architectures  
- Deploy model using Flask or FastAPI  

---

## Folder Structure

```
├── 12_CIFAR_Obj_Recognition_using_ResNet50.ipynb
├── README.md
```

---

## Key Concepts Demonstrated

- Transfer Learning  
- Deep Convolutional Neural Networks  
- Image Classification  
- Model Evaluation  
- Performance Visualization  

---

## Author

**Satyam Gajjar**  
Machine Learning Engineer  
Mumbai  
Open to Relocation  
