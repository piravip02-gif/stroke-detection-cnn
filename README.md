🧠 Detection of Ischemic and Hemorrhagic Stroke Using CNN

📌 Overview
A deep learning-based clinical diagnostic system that detects and classifies brain strokes from multi-modal MRI scans. The model identifies whether a stroke is **ischemic** or **hemorrhagic** and segments the affected brain regions — achieving **94.4% accuracy**.

> Developed as a final year project at P.A. College of Engineering and Technology, Coimbatore.

🚨 Problem Statement
- Current stroke detection systems can only identify **one stroke type** (ischemic), not both
- Manual MRI analysis by radiologists is **time-consuming and error-prone**
- Existing models perform poorly on **small lesions** in ACA brain regions
- Doctors need faster tools to distinguish stroke types for **proper treatment planning**

💡 Proposed Solution
An integrated CNN-based stroke diagnosis framework that:
- Processes **multi-modal MRI scans** (FLAIR, DWI, T1, T2)
- Performs **feature extraction, segmentation, and dual-class classification**
- Detects **both ischemic and hemorrhagic** stroke types in a single pipeline
- Provides **clinical reports** with stroke size, type, and location.

🗂️ Datasets Used
| Dataset | Purpose |
|--------|---------|
| **ISLES-2015** | Ischemic stroke detection — well-annotated lesion data |
| **BHSD** | Hemorrhagic stroke detection — bleeding region images |

⚙️ System Modules
| Module | Description |
|--------|-------------|
| Data Acquisition & Preprocessing | Collects MRI scans, cleans, normalizes, and aligns images |
| Feature Extraction & Fusion | Extracts edges, textures, and patterns from MRI sequences |
| Multi-Class Segmentation | Classifies pixels into: normal tissue / ischemic / hemorrhagic |
| Model Training & Optimization | Trains CNN with hybrid loss functions |
| Evaluation & Clinical Reporting | Generates reports with stroke size, type, and location |

🛠️ Tech Stack
- **Language:** Python
- **Libraries:** TensorFlow, Keras, NumPy, Matplotlib, OpenCV
- **MRI Modalities:** FLAIR, DWI, T1, T2
- **Model:** Convolutional Neural Network (CNN)

 📊 Results
| Metric | Value |
|--------|-------|
| **Accuracy** | **94.4%** |
| Stroke Types Detected | Ischemic + Hemorrhagic |
| Segmentation | Pixel-level classification |

✅ Advantages
- Detects **both** ischemic and hemorrhagic stroke (unlike existing systems)
- Reduces manual effort of doctors and radiologists
- Faster analysis of brain MRI scans
- Useful in **remote/rural areas** where specialists are unavailable
- Supports better clinical decision-making

🔮 Future Work
- Hospital kiosk deployment at ER and OPD counters for automatic stroke screening
- Mobile application for instant stroke screening
- Integration with hospital EHR systems
- Real-time clinical decision support with FAST protocol

 👩‍💻 Team
- Kaavika Sri S
- Nisha M
- **Piravi P**

**Guide:** Dr. M. Umaselvi, M.E., Ph.D., Associate Professor, Dept. of CSE

