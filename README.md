# CNN-Based Image Classification (3 Classes)

This repository presents an advanced **Convolutional Neural Network (CNN)** pipeline for robust image classification into three categories. The project began with a custom CNN achieving ~60% accuracy, and was then significantly improved by integrating a **pretrained MobileNetV2 backbone** combined with hyperparameter tuning. Through systematic experimentation with architecture depth, optimizer selection, and fine-tuning strategies, the final model achieved **over 89% classification accuracy**.

---

## Project Structure
- `Vision21.ipynb` → Jupyter Notebook containing the full workflow (data preprocessing, baseline CNN, backbone integration, training, evaluation, and experiments).
- Dataset is available at [Kaggle](https://www.kaggle.com/datasets/die9origephit/nike-adidas-and-converse-imaged)


---

## Methodology

### Baseline CNN
- Custom CNN built from scratch:
  - **Convolutional Layers** with ReLU activation.
  - **MaxPooling2D** for downsampling.
  - **Dropout layers** for regularization.
  - Fully connected layers with **softmax output** for 3 classes.
- Achieved ~60% accuracy on validation data.

### Transfer Learning with Backbone
- Integrated **MobileNetV2** as a pretrained backbone (trained on ImageNet).
- Fine-tuned top layers while keeping lower layers frozen initially.
- Added custom dense layers for final classification (3 outputs).
- Resulted in a dramatic performance boost, achieving >89% accuracy.

### Training Setup
- **Loss function**: Categorical Crossentropy.
- **Optimizers tested**: Adam (primary), compared against SGD.
- **Batch sizes tested**: 32 and 64.
- **Epochs**: Ranged between 20 and 50.
- **Framework**: TensorFlow/Keras with GPU acceleration.

### Hyperparameter Optimization
- Tuned learning rate, batch size, and dropout rates.
- Experimented with number of dense layers and activation functions.
- Careful tuning was critical for pushing accuracy from ~60% → ~89%.

### Evaluation
- Accuracy and loss tracked across epochs.
- Confusion matrix evaluated per-class predictions.
- Additional metrics included:
  - Precision
  - Recall
  - F1-score

---

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib, Seaborn

---

## Results
- **Baseline CNN**: Accuracy stabilized around 60%.  
- **Backbone Model (MobileNetV2 + fine-tuning)**: Accuracy increased to ~89%.  
- Confusion matrix confirmed improved class balance and generalization.
- Training/validation curves demonstrated stable convergence after tuning.
