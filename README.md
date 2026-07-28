# 🎥 Real-Time AI Cartoonifier & Privacy-Preserving Middleware System

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![React](https://img.shields.io/badge/React-Vite-61DAFB.svg)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Object_Detection-yellow.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-green.svg)

An intelligent **edge-based computer vision middleware system** designed to reduce video streaming bandwidth while preserving user privacy. The system combines **YOLOv8 semantic object detection** with **MOG2 background subtraction** to accurately identify important foreground objects such as people and vehicles, while applying non-linear bilateral filtering to cartoonify the surrounding background. This approach significantly reduces video entropy, improves compression efficiency, and inherently protects sensitive visual information.

---

# 📌 Features

- 🎯 **Semantic Subject Preservation**
  - Uses YOLOv8 to detect humans, vehicles, and other important objects.
  - Ensures foreground subjects remain clear while only the background is transformed.

- 🎨 **Real-Time Background Cartoonification**
  - Applies optimized bilateral filtering exclusively to background regions.
  - Produces visually simplified frames while preserving essential scene information.

- 📉 **Bandwidth Optimization**
  - Reduces encoded video size by up to **65.1%** under ideal conditions.
  - Lowers network bandwidth requirements without significantly affecting important visual content.

- 🔒 **Privacy-Preserving by Design**
  - Obscures sensitive background information including text, buildings, and bystanders.
  - Maintains privacy without requiring explicit image encryption.

- 🌐 **Full-Stack Dashboard**
  - Python backend for video processing.
  - React + Vite frontend for video upload, visualization, and performance benchmarking.

---

# 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| Computer Vision | Python, OpenCV, YOLOv8 |
| AI Model | Ultralytics YOLOv8 |
| Image Processing | MOG2 Background Subtraction, Bilateral Filtering |
| Frontend | React.js, Vite, JavaScript |
| Backend | Flask |

---

# 📂 Project Structure

```text
Real-Time-AI-Cartoonifier-Computer-Vision-Middleware-System
│
├── backend/
│   ├── server.py                  # Backend API server
│   ├── batch_stress_test.py       # Benchmark testing script
│   ├── train_custom_cnn.py        # CNN training script
│   ├── yolov8n.pt                 # YOLOv8 Nano model
│   └── stress_test_report.txt     # Benchmark results
│
├── frontend/
│   ├── src/                       # React components
│   ├── package.json               # Node dependencies
│   └── vite.config.js             # Vite configuration
│
├── cartoonifier.py                # Core computer vision pipeline
│
└── README.md
```

---

# ⚙️ Installation and Setup

## 1️⃣ Backend Setup

Navigate to the backend directory.

```bash
cd backend
```

Install the required Python packages.

```bash
pip install opencv-python ultralytics flask numpy
```

> **Note:** GPU acceleration requires NVIDIA CUDA and cuDNN to be properly installed.

Start the backend server.

```bash
python server.py
```

---

## 2️⃣ Frontend Setup

Open another terminal and navigate to the frontend directory.

```bash
cd frontend
```

Install the required Node packages.

```bash
npm install
```

Run the React development server.

```bash
npm run dev
```

---

# 🧠 System Architecture

```text
Input Video
      │
      ▼
YOLOv8 Object Detection
      │
      ▼
MOG2 Background Subtraction
      │
      ▼
Foreground & Motion Mask Fusion
      │
      ▼
Background Cartoonification
(Bilateral Filtering)
      │
      ▼
Privacy-Preserved Video
      │
      ▼
Reduced Bandwidth Output
```

---

# ⚙️ Processing Pipeline

### 1. Semantic Detection
YOLOv8 detects and localizes important foreground objects such as people and vehicles.

### 2. Motion Segmentation
MOG2 models the background using Gaussian Mixture Models to generate motion masks.

### 3. Mask Fusion
The semantic and motion masks are combined to accurately separate foreground from background.

### 4. Background Processing
Only the background regions undergo bilateral filtering, producing a cartoon-like appearance while leaving detected subjects untouched.

### 5. Output Generation
The processed frames are streamed or saved with significantly reduced visual complexity and improved compression efficiency.

---

# 📊 Benchmark Results

The proposed system was evaluated across seven different real-world scenarios to measure compression efficiency and computational performance.

| Environment | Bandwidth Saved | Processing Speed Improvement | Average Edges Removed |
|-------------|----------------:|-----------------------------:|----------------------:|
| Daytime Traffic | **65.1%** | **78.3% Faster** | 1525 |
| Nighttime Pedestrians | 48.4% | 68.2% Faster | 485 |
| Pitch Black (High ISO Noise) | 39.3% | 65.2% Faster | 19 |
| Rainy Weather | 26.7% | 50.2% Faster | 636 |
| PTZ / Moving Camera | 3.7% | 47.6% Faster | 385 |

> **Note:** Dynamic illumination changes (such as vehicle headlights or moving cameras) reduce the effectiveness of MOG2 background subtraction, resulting in occasional mask instability and lower compression gains.

---

# 📈 Performance Highlights

| Metric | Performance |
|---------|-------------|
| Maximum Bandwidth Reduction | **65.1%** |
| Maximum Processing Speed Improvement | **78.3% Faster** |
| Processing Technique | Selective Background Cartoonification |
| Object Detection Model | YOLOv8 Nano |
| Background Segmentation | MOG2 |

---

# 🚀 Applications

- Privacy-Preserving Video Streaming
- Smart Surveillance Systems
- Edge AI Computing
- Intelligent CCTV Analytics
- Bandwidth-Constrained IoT Networks
- Smart City Monitoring
- Video Compression Research

---

# 🔮 Future Enhancements

- 🎯 Instance segmentation using **YOLOv8-Seg** for pixel-level accuracy.

- 🎥 Support real-time webcam and IP camera streaming.

- ⚡ GPU optimization using TensorRT and CUDA acceleration.

- ☁️ Deploy as a cloud-based microservice for scalable processing.

- 🤖 Adaptive filtering using reinforcement learning to dynamically balance privacy and visual quality.

- 📊 Add a live analytics dashboard showing bandwidth savings, FPS, and compression metrics.

---

# 👨‍💻 Developed By

**Gowtham Hari S**

An advanced **Computer Vision** and **Edge AI** project demonstrating the integration of **deep learning**, **semantic segmentation**, **background modeling**, and **privacy-preserving video processing** for efficient and intelligent multimedia transmission.
