<div align="center">

# Carvis

[![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat-square)]() [![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/main/LICENSE) [![Çankaya University](https://img.shields.io/badge/Çankaya-University-CC0000?style=flat-square)](https://www.cankaya.edu.tr/) [![Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR)

**Medical Visualization in Virtual Reality**

*A senior capstone project at Çankaya University · CENG 407/408 · 2025–2026*

![Brain, lung and liver segmentation scan](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/Documents/organs-scan.gif)

</div>

---

### Project Description

**Carvis** processes medical imaging data and converts it into highly accurate, patient-specific 3D anatomical models. These models are visualized as an interactive AR/VR simulation environment, primarily compatible with the Meta Quest 3 headset.

By utilizing both augmented and virtual reality modes, the system enables users to explore anatomical structures in realistic digital or real-world contexts, supporting applications such as **medical education**, **procedural guidance**, and **surgical planning**.

Developed using the Unity 3D game engine, the simulation provides advanced interaction features including virtual manipulation (move, rotate, scale) and real-time virtual slicing to precisely examine internal anatomical details. A clinical question-answering layer powered by a locally hosted language model lets users query the scene in natural language, while a hybrid structured report consolidates all findings into a single output.

---

### Key Features

| | Feature | Description |
| :---: | :--- | :--- |
| 🧠 | **3D Segmentation** | nnU-Net based, patient-specific organ and lesion masks from MRI / CT |
| 📐 | **Quantitative Metrics** | Lesion volume, count, maximum diameter and atlas-backed localization |
| 🥽 | **Immersive VR / AR** | Volume rendering on Meta Quest 3 with real-time virtual slicing |
| 💬 | **Clinical Q&A** | Evidence-linked answers from a locally hosted language model |
| 📄 | **Structured Reports** | Automatically generated, traceable clinical report drafts |
| 🔒 | **Fully Offline** | All processing runs locally — no cloud transfer of patient data |

---

### System Pipeline

<div align="center">

![Carvis Pipeline](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/Documents/pipeline.svg)

</div>

The Carvis workflow connects seven modular components — from raw medical scan to immersive VR rendering. After mask validation, the pipeline branches into anatomical localization and clinical Q&A, which are merged into a hybrid report before being delivered to the XR layer. For a detailed walkthrough of each component, see [3. Methodology](3.-Methodology).

---

### Tech Stack

<div align="center">

**Desktop & Backend**

![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Electron](https://img.shields.io/badge/Electron-2C2E3B?style=flat-square&logo=electron&logoColor=9FEAF9) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**AI & Segmentation**

![nnU-Net](https://img.shields.io/badge/nnU--Net_v2-EE4C2C?style=flat-square) ![SimpleITK](https://img.shields.io/badge/SimpleITK-FF6F00?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Qwen 2.5](https://img.shields.io/badge/Qwen_2.5-615CED?style=flat-square) ![llama.cpp](https://img.shields.io/badge/llama.cpp-1C1C1C?style=flat-square)

**XR / Visualization**

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white) ![Meta Quest 3](https://img.shields.io/badge/Meta_Quest_3-0467DF?style=flat-square&logo=meta&logoColor=white)

</div>

---

## Documents
| Document | Wiki Page | PDF |
| :--- | :---: | :---: |
| Literature & Related Work | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/1.-Literature-Review) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Literature_Review.pdf) |
| Dataset Description & Preprocessing | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/2.-Dataset-Description-&-Preprocessing) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Dataset_Description_%26_Preprocessing_MedVisVR.pdf) |
| Methodology | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/3.-Methodology) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Methodology_Report.pdf) |
| 408 Final Report | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/Final_Report) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/408_final_report.pdf) |
| Poster | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/Poster) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng408_Poster.pdf) |
| CARVIS Presentation | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/Ceng407%E2%80%90408-Presentation-CARVIS) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/408_CARVIS.pdf) |
| YouTube Video Demo | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/Youtube-Video-Demo) | — |

### Advisor

**Assoc. Prof. Dr. Gül Tokdemir**
Department of Computer Engineering · Çankaya University

---

### Team Members

| Student Number | Team Member |
| :---: | :--- |
| 202111012 | Alperen Berke Çetinkaya |
| 202211052 | Muhammed Yusuf Özcan |
| 202211011 | Sezer Ataş |
| 202211061 | Mete Serpil |
