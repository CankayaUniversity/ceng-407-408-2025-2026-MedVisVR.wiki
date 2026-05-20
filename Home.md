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

### System Pipeline

<div align="center">

![Carvis Pipeline](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/Documents/pipeline.svg)

</div>

The Carvis workflow connects seven modular components — from raw medical scan to immersive VR rendering. After mask validation, the pipeline branches into anatomical localization and clinical Q&A, which are merged into a hybrid report before being delivered to the XR layer. For a detailed walkthrough of each component, see [3. Methodology](3.-Methodology).

---

## Documents

| Document | Wiki Page | PDF |
| :--- | :---: | :---: |
| Literature & Related Work | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/1.-Literature-Review) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Literature_Review.pdf) |
| Dataset Description & Preprocessing | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/2.-Dataset-Description-&-Preprocessing) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Dataset_Description_%26_Preprocessing_MedVisVR.pdf) |
| Methodology | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/3.-Methodology) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Methodology_Report.pdf) |
| Final Report | — | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Final_report.pdf) |
| Poster | [Open](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/Poster) | [Download](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng408_Poster.pdf) |

---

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
