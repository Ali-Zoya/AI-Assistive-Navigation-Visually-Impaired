# 🚶‍♀️ VisionAssist: AI Navigation for Visually Impaired

## 📌 Overview

VisionAssist is a Computer Vision-based assistive system designed to help visually impaired individuals navigate safely. It uses deep learning to estimate depth from a single image and provides intelligent voice alerts about obstacles and safe directions.

---

## 🎯 Problem Statement

Visually impaired individuals often struggle with safe navigation due to limited awareness of obstacles in their surroundings. Traditional tools like canes detect only nearby objects and lack directional intelligence.

---

## 💡 Solution

This project uses AI-based depth estimation to:

- Understand the 3D structure of the environment
- Detect nearby obstacles
- Provide navigation guidance (Left / Right / Clear Path)
- Generate voice alerts for user assistance

---

## 🚀 Features

- 🧠 Depth estimation using MiDaS model
- 🚧 Obstacle detection (Left, Center, Right)
- 🔊 Voice alerts using Text-to-Speech
- 📊 Depth map visualization
- 🖼 Works with single image input
- ⚡ Lightweight and easy to run

---

## 🧠 How It Works

1. **Input Image**
   - User uploads an image

2. **Depth Estimation**
   - MiDaS model generates a depth map

3. **Region Division**
   - Image is divided into 3 parts:
     - Left
     - Center
     - Right

4. **Obstacle Detection**
   - Mean depth is calculated for each region
   - Threshold determines if an object is close

5. **Decision Logic**
   - Obstacle ahead → Suggest LEFT/RIGHT
   - Side obstacle → Warning message

6. **Voice Output**
   - Text-to-Speech converts alert into audio

---

## 🛠️ Tech Stack

- Python
- OpenCV
- PyTorch
- MiDaS (Depth Estimation Model)
- NumPy
- Matplotlib
- gTTS (Google Text-to-Speech)
- PIL

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/AI-Assistive-Navigation-Visually-Impaired.git
cd AI-Assistive-Navigation-Visually-Impaired
```