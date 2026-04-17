# Human-fall-detection
**Overview**

TourFlow is a real-time video surveillance system designed to detect human fall events using advanced computer vision and deep learning techniques. The system integrates pose estimation, segmentation, temporal modeling, and ensemble learning to achieve high accuracy and robustness.

**This project is especially useful for:**

🏥 Healthcare monitoring
👵 Elderly care systems
🏠 Smart home surveillance
🚨 Public safety applications
🎯 Problem Statement

**Detecting falls in real-world environments is challenging due to:**

Similar movements (e.g., sitting vs falling)
Background noise and occlusions
Limitations of wearable devices

This project aims to build a non-intrusive, accurate, and real-time fall detection system using video data.

🧠 Key Features
✅ Real-time fall detection from video streams
✅ Pose-based motion analysis using skeletal keypoints
✅ Background noise reduction using segmentation
✅ Temporal modeling with LSTM & BiLSTM
✅ Ensemble learning using XGBoost
✅ Probability calibration for reliable predictions

**🏗️ System Architecture
🔹 Pipeline Overview**
Input Video
Frame Extraction
Pose Estimation (AlphaPose)
Segmentation (SAM)
Feature Extraction
Temporal Modeling (LSTM / BiLSTM)
Ensemble Learning (XGBoost Stacking)
Calibration
Final Prediction (Fall / No Fall)
⚙️ Technologies Used
👨‍💻 Programming & Frameworks
Python (3.8+)
TensorFlow / Keras
PyTorch
OpenCV
📚 Libraries
NumPy, Pandas
Scikit-learn
XGBoost
🤖 Models Used
AlphaPose (Pose Estimation)
SAM (Segment Anything Model)
LSTM & BiLSTM (Temporal Modeling)
XGBoost (Ensemble Meta-Model)
📂 Dataset
Fall Detection Dataset (Kaggle)
~3140 video samples
Two classes:
Fall
No Fall
Data Format:
Raw videos
CSV files containing:
17 keypoints (x, y coordinates)
Confidence scores
📊 Model Performance
Model	Accuracy	Precision	Recall	F1-Score
AlphaPose + LSTM	90%	0.90	0.90	0.90
AlphaPose + BiLSTM	⭐ 95%	0.95	0.95	0.95
SAM + BiLSTM	86%	0.86	0.85	0.86
Ensemble (XGBoost)	89%	0.89	0.89	0.89
Calibrated Ensemble	89%	0.89	0.89	0.89

👉 Best Individual Model: AlphaPose + BiLSTM
👉 Best Robust System: Ensemble + Calibration

🔥 Key Innovations
Combination of pose + segmentation + temporal modeling
Stacking ensemble using XGBoost
Calibration techniques for reliable predictions
Multi-model pipeline improves generalization

🖥️ System Requirements
💻 Hardware
Intel i5 or higher
8GB RAM (16GB recommended)
GPU (optional but recommended)
20GB storage
🧪 Software
Windows / Linux
Python 3.8+
Jupyter Notebook / Google Colab

Future Scope
📱 Real-time deployment on edge devices
🤖 Transformer-based models (advanced architectures)
📡 Multi-modal data integration (wearables + video)
🚨 Automated alert system
🌍 More diverse datasets for better generalization
