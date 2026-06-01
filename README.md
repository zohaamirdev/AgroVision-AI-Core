# MOdel code
https://colab.research.google.com/drive/11efB0icgxT0H3dxKOPPysNglz1FKBK5u

# 🌾 Agro-Vision AI Core
**Custom-trained CNN model for Disease Detection in Staple Crops (Rice, Wheat, Corn)**

Agro-Vision is the intelligence engine behind the Smart Farming Ecosystem. It uses Deep Learning to diagnose crop diseases with high precision, helping farmers take timely action to save their yields.

---

### 🚀 Performance Highlights
*   **Model Accuracy:** `86%` (Validation Accuracy)
*   **Crops Covered:** Rice, Wheat, Corn
*   **Frameworks:** TensorFlow / Keras
*   **Environment:** Trained on Google Colab with GPU acceleration

---

### 🧠 Model Architecture
I built a **Convolutional Neural Network (CNN)** optimized for agricultural image data.
*   **Data Augmentation:** Implemented rotation, zoom, and flips to handle real-world messy data.
*   **Regularization:** Used Dropout layers to prevent overfitting and ensure better generalization.
*   **Optimization:** Fine-tuned the model using the **Adam Optimizer**.

---

### 📂 Dataset & Pre-processing
Instead of using a generic dataset, I curated a custom collection of healthy and diseased leaf images for Rice, Wheat, and Corn.
*   **Cleaning:** Removed blurry and irrelevant images to maintain high data quality.
*   **Scaling:** Normalized images to `224x224` for consistent model input.

---

### 🛠️ How to Use (Inference)
Since the full app is under development, you can test the model core using the provided  Notebook:
1. Open `Agro_Vision_Training.ipynb` in Google Colab.
2. Upload a sample image of a Rice, Wheat, or Corn leaf.
3. Run the inference cell to see the predicted disease and confidence score.

---