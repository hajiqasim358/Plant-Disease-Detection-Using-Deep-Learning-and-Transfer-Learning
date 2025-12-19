# Plant Disease Detection Using Deep Learning

This repository presents a deep learning based system for multi class plant disease classification using leaf images. The work focuses on evaluating convolutional neural networks and transfer learning models for accurate disease recognition across different crop species.

---

## Dataset

The experiments are conducted using the Plant Disease Detection dataset available on Kaggle.  
The dataset contains labeled images of healthy and diseased plant leaves from multiple crop categories.

Images are preprocessed using resizing and normalization before training and evaluation.

---

## Methodology

### Data Preprocessing
• Image resizing and normalization  
• Stratified train, validation, and test split  
• Class distribution preservation  

### Model Architectures
• Baseline Convolutional Neural Network  
• MobileNetV2 using transfer learning  
• VGG19 using transfer learning  
• ResNet50 using transfer learning  

### Training Configuration
• Optimizer: Adam  
• Loss function: Categorical Cross Entropy  
• Evaluation metrics: Test accuracy, top three accuracy, loss, confusion matrix  

---

## Experimental Results

Baseline CNN  
Test Accuracy: 93.52 percent  
Top Three Accuracy: 99.35 percent  

MobileNetV2  
Test Accuracy: 97.15 percent  
Top Three Accuracy: 100 percent  

VGG19  
Test Accuracy: 97.48 percent  
Top Three Accuracy: 99.91 percent  

ResNet50  
Test Accuracy: 98.88 percent  
Top Three Accuracy: 100 percent  

Best performing model: ResNet50 achieved the highest accuracy and the most stable predictions across all classes.

---

## Evaluation and Analysis

All models were evaluated using confusion matrices, accuracy curves, and loss curves. Transfer learning based models showed significantly reduced class level misclassification compared to the baseline CNN.

---

## Project Structure

dataset  
 plant disease images  

notebooks  
 Plant Disease Detection notebook  

models  
 trained models  

results  
 confusion matrices  
 accuracy and loss curves  
 sample predictions  

README.md

---

## How to Run

1. Clone the repository  
2. Download the dataset from Kaggle and place it inside the dataset directory  
3. Open the notebook in the notebooks folder  
4. Run all cells sequentially  

---

## Key Contributions

• Comparative evaluation of CNN and transfer learning models  
• Demonstration of transfer learning effectiveness for plant disease classification  
• Detailed performance analysis using multiple evaluation metrics  

---

## Future Work

• Evaluation on real world field images  
• Model optimization for edge and mobile deployment  
• Integration of explainability methods such as Grad CAM  

---

## Author

Haji Qasim  
Master’s Student in Data Science  
FAST National University  

---

## License

This project is intended for academic and educational use only.
