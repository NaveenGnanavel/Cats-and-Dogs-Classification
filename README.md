# Cats and Dogs Classification Using CNN

## Project Overview

The Cats and Dogs Classification project is a deep learning-based image classification application that uses Convolutional Neural Networks (CNN) to identify whether an input image contains a cat or a dog.

The main objective of this project is to develop a CNN-based image classification system that can automatically recognize cats and dogs from images. The project includes dataset collection, image preprocessing, model development, training, evaluation, and image prediction.

## Project Objectives

- Develop a deep learning model to classify cat and dog images.
- Perform image preprocessing and data preparation.
- Build a custom CNN architecture for image classification.
- Train and evaluate the CNN model.
- Analyze model performance using evaluation metrics.
- Predict the category of new input images.

## Project Approach

The project follows a structured deep learning workflow. Initially, the Cats and Dogs dataset is collected and organized into separate Cat and Dog folders. The images are validated to identify corrupted or unreadable files, resized to a consistent dimension, and normalized before training. The prepared dataset is divided into training and validation sets. A Convolutional Neural Network architecture is then developed and trained using the prepared dataset. The model's performance is evaluated using accuracy, precision, recall, and F1-score. Finally, the trained model is used to classify new images into Cat or Dog categories.

## Dataset Description

The project uses the Cats and Dogs image dataset, which contains two image categories:

- **Cat**
- **Dog**

The images contain variations in appearance, background, lighting conditions, orientation, and dimensions.

### Dataset Source

The dataset was provided through the DataMites project resources.

**Dataset Download Link:**

[Download Cats and Dogs Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/CNN-PROJECT-7-11/Cats-Dogs-2.zip)

### Dataset Directory Structure

The dataset is maintained locally and organized as follows:

```text
data/
└── PetImages/
    ├── Cat/
    │   ├── 0.jpg
    │   ├── 1.jpg
    │   └── ...
    └── Dog/
        ├── 0.jpg
        ├── 1.jpg
        └── ...
```

**Note:** The dataset is not uploaded to GitHub because of its size. Download and extract it locally before running the notebook.

## Data Preprocessing

The following preprocessing techniques are used:

- Image validation to identify corrupted or unreadable files.
- Removal or exclusion of invalid image files.
- Image resizing to maintain consistent input dimensions.
- Pixel normalization to scale image values.
- Label assignment for Cat and Dog categories.
- Splitting the dataset into training and validation sets.
- Batch processing for efficient model training.

## Model Used

This project uses a custom Convolutional Neural Network (CNN) architecture for image classification. The CNN consists of convolutional layers that extract important visual features from input images, followed by max pooling layers that reduce spatial dimensions. A global average pooling layer converts the extracted feature maps into a compact representation. A fully connected dense layer learns classification patterns, while dropout regularization helps reduce overfitting. Finally, a sigmoid activation function is used in the output layer to classify images into two categories: Cat and Dog.

## Model Evaluation

The trained CNN model is evaluated using the following performance metrics:

| Metric | Description |
|---|---|
| Accuracy | Measures the overall percentage of correct predictions. |
| Precision | Measures the correctness of positive predictions. |
| Recall | Measures how effectively positive samples are identified. |
| F1-Score | Balances precision and recall. |

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model development |
| NumPy | Numerical operations |
| Pandas | Data handling |
| Matplotlib | Data visualization |
| Scikit-learn | Model evaluation |
| Pillow | Image processing |
| Jupyter Notebook | Development environment |

## Project Folder Structure

```text
Cats-and-Dogs-Classification/
│
├── data/
│   └── PetImages/
│       ├── Cat/
│       └── Dog/
│
├── models/
│   ├── .gitkeep
│   ├── class_names.json
│   ├── cats_dogs_classification_model.keras
│   └── best_cats_dogs_model.keras
│
├── outputs/
│   ├── .gitkeep
│   ├── accuracy_plot.png
│   ├── classification_report.csv
│   ├── confusion_matrix.png
│   ├── loss_plot.png
│   └── sample_images.png
│
├── Cat_and_Dog_Classification.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

**Note:** The `data/` folder is maintained locally and excluded from GitHub using `.gitignore`. The `.gitkeep` files are included to preserve the `models/` and `outputs/` directories in Git.

## Models Folder Description

The `models/` folder contains the trained model files and class label information.

- **class_names.json:** Stores the class labels used by the trained classification model.
- **cats_dogs_classification_model.keras:** Contains the saved CNN classification model.
- **best_cats_dogs_model.keras:** Contains the best model checkpoint obtained during training.
- **.gitkeep:** Helps preserve the models directory in Git.

## Outputs Folder Description

The `outputs/` folder contains the visualizations and evaluation results generated during model training and testing.

- **accuracy_plot.png:** Displays the training and validation accuracy over the epochs.
- **classification_report.csv:** Contains classification evaluation metrics, including precision, recall, F1-score, and support.
- **confusion_plot.png:** Visualizes the confusion matrix to show correct and incorrect predictions.
- **loss_plot.png:** Displays the training and validation loss over the epochs.
- **sample_image.png:** Contains a sample image used for visualization or prediction.
- **.gitkeep:** Helps preserve the outputs directory in Git.

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Cats-and-Dogs-Classification.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Cats-and-Dogs-Classification
```

### Step 3: Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 5: Download the Dataset

Download the dataset using the link provided in the Dataset Description section. Extract it locally into the `data/PetImages/` directory.

Ensure the Cat and Dog folders are available before executing the notebook.

### Step 6: Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `Cat_and_Dog_Classification.ipynb` and execute the notebook cells in sequence.

## Expected Outputs

After successfully executing the notebook, the project generates:

- A trained CNN classification model.
- Training and validation accuracy visualization.
- Training and validation loss visualization.
- Confusion matrix visualization.
- Classification report in CSV format.
- Sample image visualization.
- Predictions for new cat and dog images.

## Future Enhancements

- Increase dataset diversity to improve model generalization.
- Apply advanced data augmentation techniques.
- Improve classification performance through hyperparameter tuning.
- Develop a web-based interface for image prediction.
- Extend the classification system to recognize additional animal categories.

## Conclusion

The Cats and Dogs Classification project demonstrates the application of deep learning and Convolutional Neural Networks in computer vision. By developing and training a custom CNN architecture, the project aims to automatically identify whether an input image contains a cat or a dog. The implementation provides practical experience in image preprocessing, CNN model development, model training, performance evaluation, and image classification. This project also demonstrates how deep learning techniques can be applied to solve real-world image recognition problems.

## Author

**Naveen Gnanavel**

- **GitHub:** [NaveenGnanavel](https://github.com/NaveenGnanavel)
- **LinkedIn:** [Naveen Gnanavel](https://www.linkedin.com/in/naveen-gnanavel-a570a1301/)

---

**Project Category:** Deep Learning | Computer Vision | Image Classification

**Developed Using:** Python, TensorFlow, Keras, and CNN
