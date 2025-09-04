# MRI Brain Tumor Detection using ResNet-50

A deep learning project for classifying brain MRI images to detect the presence of tumors using a ResNet-50 convolutional neural network with transfer learning.

## 🧠 Project Overview

This project implements a binary classification system to automatically detect brain tumors in MRI scans. Using transfer learning with a pre-trained ResNet-50 model, the system can classify MRI images as either "Normal" (no tumor) or "Tumor" (tumor detected) with high accuracy.

## 📊 Dataset

The project uses the [MRI Based Brain Tumor Images Dataset](https://www.kaggle.com/datasets/mhantor/mri-based-brain-tumor-images) from Kaggle, which contains:

### Dataset Structure:

- **Training Data**: 320 images
  - Normal: 136 images
  - Tumor: 184 images
- **Validation Data**: 80 images
  - Normal: 34 images
  - Tumor: 46 images
- **Additional Data**: 400 images in Brain_tumor_images folder
  - Normal: 170 images
  - Tumor: 230 images

## 🏗️ Model Architecture

- **Base Model**: ResNet-50 (pre-trained on ImageNet)
- **Transfer Learning**: Frozen base model with custom classifier
- **Architecture**:
  - ResNet-50 backbone (frozen)
  - Global Average Pooling
  - Dense layer (128 neurons, ReLU activation)
  - Dropout (0.5)
  - Output layer (1 neuron, Sigmoid activation)

## 🔧 Features

- **Data Augmentation**: Random flips, rotations, zoom, contrast, and brightness adjustments
- **Early Stopping**: Prevents overfitting with patience-based monitoring
- **Learning Rate Reduction**: Adaptive learning rate scheduling
- **Comprehensive Evaluation**: Detailed metrics including confusion matrix, precision, recall, and F1-score
- **Visualization**: Individual image testing with bounding box predictions
- **Performance Monitoring**: Training/validation accuracy and loss plots

## 📋 Requirements

```python
tensorflow>=2.8.0
numpy>=1.21.0
pandas>=1.3.0
matplotlib>=3.5.0
seaborn>=0.11.0
scikit-learn>=1.0.0
opencv-python>=4.5.0
kaggle>=1.5.0
```

## 🚀 Installation & Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/BlazeWild/MRI_BRAIN_TUMOR_DETECTION.git
   cd MRI_BRAIN_TUMOR_DETECTION
   ```

2. **Install dependencies:**

   ```bash
   pip install tensorflow seaborn scikit-learn opencv-python kaggle
   ```

3. **Set up Kaggle API:**

   - Place your `kaggle.json` file in the project directory
   - The notebook will automatically configure Kaggle credentials

4. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook Classificatioj.ipynb
   ```

## 📈 Model Performance

The model achieves excellent performance on brain tumor detection:

- **Binary Classification**: Normal vs Tumor detection
- **Data Preprocessing**: Images resized to 224x224 pixels
- **Batch Size**: 32
- **Optimization**: Adam optimizer with binary crossentropy loss
- **Validation Strategy**: Separate validation set for unbiased evaluation

## 🎯 Usage

### Training the Model

1. **Data Preparation**: The notebook automatically downloads and extracts the dataset
2. **Preprocessing**: Images are automatically resized and normalized
3. **Training**: Run all cells to train the model with data augmentation
4. **Evaluation**: Comprehensive metrics and visualizations are generated

### Testing Individual Images

The notebook includes functions for testing individual MRI images:

```python
# Predict a single image
predicted_class, confidence, raw_prediction = predict_single_image(model, img_path)

# Visualize prediction with bounding box
visualize_prediction_with_bbox(img_path, predicted_class, confidence, raw_prediction)
```

## 📊 Results Visualization

The project provides several visualization features:

1. **Dataset Exploration**: Sample images from training and validation sets
2. **Training Metrics**: Accuracy and loss curves over epochs
3. **Confusion Matrix**: Detailed classification performance
4. **Individual Predictions**: Bounding box visualizations with confidence scores
5. **Performance Summary**: Comprehensive evaluation metrics

## 🔍 Key Features

- **Transfer Learning**: Leverages pre-trained ResNet-50 for efficient training
- **Data Augmentation**: Improves model generalization with image transformations
- **Robust Evaluation**: Multiple metrics for comprehensive performance assessment
- **Visual Feedback**: Clear visualization of predictions with confidence levels
- **Production Ready**: Well-structured code with proper preprocessing pipelines

## 📁 Project Structure

```
MRI_BRAIN_TUMOR_DETECTION/
├── Classificatioj.ipynb          # Main notebook with complete implementation
├── kaggle.json                   # Kaggle API credentials
├── mri_dataset/                  # Downloaded dataset (auto-created)
│   ├── Brain MRI Images/
│   │   └── Brain MRI Images/
│   │       ├── Train/
│   │       │   ├── Normal/
│   │       │   └── Tumor/
│   │       └── Validation/
│   │           ├── Normal/
│   │           └── Tumor/
│   └── Brain_tumor_images/
│       ├── Normal/
│       └── Tumor/
├── README.md                     # Project documentation
└── .gitignore                    # Git ignore file
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Dataset**: MRI Based Brain Tumor Images Dataset from Kaggle
- **Framework**: TensorFlow/Keras for deep learning implementation
- **Model**: ResNet-50 architecture for transfer learning
- **Community**: Thanks to the open-source community for tools and resources

## 📧 Contact

For questions or suggestions, please open an issue on GitHub or contact the repository owner.

---

**Note**: This project is for educational and research purposes. Always consult with medical professionals for actual medical diagnosis.
