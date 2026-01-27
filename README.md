# Dog vs Cat Classifier

A deep learning project that uses Convolutional Neural Networks (CNN) to classify images of dogs and cats.

## Overview

This project implements a binary image classifier using TensorFlow/Keras to distinguish between images of dogs and cats. The model is trained on the Dogs vs Cats dataset from Kaggle.

## Dataset

- **Source**: Kaggle Dogs vs Cats dataset
- **Training samples**: 20,000 images
- **Test samples**: 5,000 images
- **Classes**: 2 (Dogs and Cats)
- **Image size**: 256x256 pixels

## Model Architecture

The CNN model consists of:
- 3 Convolutional layers (32, 64, 128 filters)
- MaxPooling layers after each convolution
- Flatten layer
- 2 Dense layers (128, 64 neurons)
- Output layer with sigmoid activation

<img width="679" height="482" alt="Model Architecture" src="https://github.com/user-attachments/assets/2117b0f3-4a82-4738-8ec8-378fdd5334b6" />

### Data Augmentation

The training data is augmented with:
- Random horizontal and vertical flips
- Random rotation (20%)
- Random zoom (20%)

## Performance

- **Final Training Accuracy**: ~76%
- **Final Validation Accuracy**: ~74%
- **Training Epochs**: 10

## Project Structure

```
Dog-Cat-Classifier/
├── notebook/
│   └── cats_v_dog.ipynb    # Jupyter notebook with model training
├── .gitignore              # Git ignore file
├── requirements.txt        # Python dependencies
└── README.md              # Project documentation
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Rishi-0904/Dog-Cat-Classifier.git
cd Dog-Cat-Classifier
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Training the Model

Open and run the Jupyter notebook:
```bash
jupyter notebook notebook/cats_v_dog.ipynb
```

The notebook includes:
- Dataset download using kagglehub
- Data preprocessing and augmentation
- Model architecture definition
- Training process
- Performance visualization

## Requirements

- Python 3.8+
- TensorFlow 2.10+
- Kagglehub
- Matplotlib
- NumPy
- Pillow

## Results

The model achieves approximately 74% accuracy on the validation set after 10 epochs of training. Training and validation accuracy/loss curves show steady improvement with some overfitting in later epochs.

## Future Improvements

- Implement transfer learning with pre-trained models (VGG16, ResNet, etc.)
- Add early stopping and learning rate scheduling
- Increase training epochs with proper regularization
- Create a web interface for real-time predictions
- Deploy the model as a REST API

## License

This project is open source and available under the MIT License.

## Author

Rishi

## Acknowledgments

- Kaggle for providing the Dogs vs Cats dataset
- TensorFlow/Keras team for the deep learning framework
