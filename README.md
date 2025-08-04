# 🐶🐱 Dog vs Cat Classifier – VGG16 Transfer Learning (99.8% Accuracy)

This is a transfer learning-based binary image classification project that classifies images of cats and dogs using the **VGG16** model as a feature extractor. It was built using TensorFlow and Keras, and trained on a popular Kaggle dataset. This project significantly improves upon my first CNN model and demonstrates the power of pre-trained models in deep learning.

---

## 🧠 Model Overview

- **Model Type**: Transfer Learning with VGG16 (Frozen Conv Layers)
- **Frameworks**: TensorFlow and Keras
- **Training Accuracy**: 99.67%
- **Validation Accuracy**: 99.8%
- **Overfitting Notice**: Very minimal overfitting due to freezing convolutional base and using regularization in dense layers.

---

## 📁 Dataset

- **Source**: Dogs vs. Cats Dataset on Kaggle
- **Classes**: 2 (Cats, Dogs)
- **Total Images**: 25,000 (used a subset during training for faster iteration)

---

## 🚀 How I Trained It

The model was trained using Google Colab to leverage GPU acceleration. The VGG16 model was used as a fixed feature extractor, with only the top classifier (dense layers) being trainable.

### Key steps:
- Downloaded dataset using the Kaggle API.
- Resized and normalized images.
- Loaded the VGG16 model with `include_top=False`.
- Froze all convolutional layers.
- Added custom dense layers (Flatten → Dense(256) → Dropout → Dense(1)).
- Trained using `model.fit()` with binary crossentropy and Adam optimizer.

---

## 🛠 Tech Stack

- Python  
- TensorFlow / Keras  
- Google Colab  
- Matplotlib / NumPy  

---

## 📌 Learnings

- Learned how to apply transfer learning using VGG16.
- Understood how freezing layers helps prevent overfitting on small datasets.
- Saw firsthand how pretrained models boost performance drastically.
- Improved model generalization with minimal training time and compute.

---

## 🙋‍♂️ Author

**Snehit Singh**  
This is my second deep learning project and marks a big step forward in my Computer Vision journey.  
Feel free to check out my [first CNN project]([https://github.com/your-username/old-repo-name](https://github.com/snehit20/Cat-Vs-Dog-Classification)) and see the progress!

---

## 📄 License

This project is licensed for learning and educational purposes only.
