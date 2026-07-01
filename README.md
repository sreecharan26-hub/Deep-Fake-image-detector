# 🛡️ Deepfake Image Forensics Detection

> A Python-based image forensics project that analyzes and compares original and AI-generated images using multiple digital forensic techniques.

---

## 📌 Overview

With the rapid advancement of AI-generated images, distinguishing real images from synthetic ones has become increasingly challenging. This project performs forensic analysis on images using classical image processing techniques to identify possible signs of manipulation or AI generation.

---

## ✨ Features

* 📷 Compare Original and AI-Generated Images
* 🔍 Error Level Analysis (ELA)
* 🌈 Heatmap Visualization
* 📊 FFT (Fast Fourier Transform) Frequency Analysis
* 📈 Pixel Statistics Comparison
* 🖼️ Side-by-side Result Visualization
* ⚡ Simple, Lightweight, and Easy to Run

---

## 🛠️ Technologies Used

* Python 3
* OpenCV
* NumPy
* Matplotlib
* Pillow (PIL)

---

## 📂 Project Structure

```text
Deepfake-Image-Forensics/
│
├── main.py
├── original.jpg
├── ai_generated.jpg
├── README.md
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone <repository-url>
cd Deepfake-Image-Forensics
```

Install the required packages:

```bash
pip install opencv-python numpy matplotlib pillow
```

---

## ▶️ Run the Project

Execute the program:

```bash
python main.py
```

Select or provide:

* Original Image
* AI-Generated Image

The program will generate:

* Original Image Display
* AI Image Display
* Error Level Analysis (ELA)
* Heatmaps
* FFT Frequency Analysis
* Pixel Statistics

---

## 🔬 Methodology

### 1️⃣ Image Loading

Reads and displays the original and AI-generated images.

### 2️⃣ Error Level Analysis (ELA)

Highlights compression inconsistencies that may reveal image manipulation.

### 3️⃣ Heatmap Generation

Visualizes suspicious regions detected from the ELA output.

### 4️⃣ FFT Frequency Analysis

Analyzes frequency-domain patterns to identify abnormal image characteristics.

### 5️⃣ Pixel Statistics

Compares the mean and standard deviation of pixel values between the two images.

---

## 📊 Sample Output

The application displays:

* 🖼️ Original vs AI Image
* 🔍 ELA Images
* 🌈 Heatmaps
* 📉 FFT Spectrum
* 📋 Pixel Statistics

---

## 📚 Applications

* Deepfake Detection
* Digital Image Forensics
* Media Verification
* Academic Research
* Cybersecurity Awareness

---

## ⚠️ Limitations

* Uses traditional image processing techniques rather than deep learning.
* Results may vary depending on image quality and compression.
* Intended for educational and research purposes.

---

## 🔮 Future Enhancements

* CNN-based Deepfake Detection
* Confidence Score Prediction
* Grad-CAM Visualization
* Support for Batch Processing
* Web Interface using Streamlit
* Real-time Image Analysis

---

## 👨‍💻 Author

**Sree Charan**

Computer Engineering Student

---

## 📜 License

This project is intended for educational and research purposes.
