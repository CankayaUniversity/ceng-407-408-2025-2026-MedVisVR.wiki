<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Carvis</h2>
<p><a href="https://claude.ai/chat/21a3fe0e-106f-457d-950e-8d4afb06658c"><img src="https://img.shields.io/badge/Status-In_Development-orange?style=flat-square" alt="Status"></a> <a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="License"></a> <a href="https://www.cankaya.edu.tr/"><img src="https://img.shields.io/badge/%C3%87ankaya-University-CC0000?style=flat-square" alt="Çankaya University"></a> <a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR"><img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&amp;logo=github" alt="Repository"></a></p>
<p><em>Medical Visualization in Virtual Reality · A senior capstone project at Çankaya University · CENG 407/408 · 2025–2026</em></p>
<hr>
<h3>Project Description</h3>
<p><strong>Carvis</strong> processes medical imaging data and converts it into highly accurate, patient-specific 3D anatomical models. These models are visualized as an interactive AR/VR simulation environment, primarily compatible with the Meta Quest 3 headset.</p>
<p>By utilizing both augmented and virtual reality modes, the system enables users to explore anatomical structures in realistic digital or real-world contexts, supporting applications such as <strong>medical education</strong>, <strong>procedural guidance</strong>, and <strong>surgical planning</strong>.</p>
<p>Developed using the Unity 3D game engine, the simulation provides advanced interaction features including virtual manipulation (move, rotate, scale) and real-time virtual slicing to precisely examine internal anatomical details. A clinical question-answering layer powered by a locally hosted language model lets users query the scene in natural language, while a hybrid structured report consolidates all findings into a single output.</p>
<hr>
<h3>System Pipeline</h3>
<p><img src="https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/Documents/pipeline.svg" alt="Carvis Pipeline"></p>
<p>The Carvis workflow connects seven modular components — from raw medical scan to immersive VR rendering. After mask validation, the pipeline branches into anatomical localization and clinical Q&amp;A, which are merged into a hybrid report before being delivered to the XR layer. For a detailed walkthrough of each component, see <a href="https://claude.ai/chat/3.-Methodology">3. Methodology</a>.</p>
<hr>
<h2>Documents</h2>
<h3>Literature &amp; Related Work</h3>
<ul>
<li><a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/1.-Literature-Review">1. Literature Review</a></li>
<li><a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Literature_Review.pdf">Literature Review (PDF)</a></li>
</ul>
<h3>Dataset Description &amp; Preprocessing</h3>
<ul>
<li><a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/2.-Dataset-Description-&amp;-Preprocessing">2. Dataset Description &amp; Preprocessing</a></li>
<li><a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Dataset_Description_%26_Preprocessing_MedVisVR.pdf">Dataset Description &amp; Preprocessing (PDF)</a></li>
</ul>
<h3>Methodology</h3>
<ul>
<li><a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/3.-Methodology">3. Methodology</a></li>
<li><a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Methodology_Report.pdf">Methodology Report (PDF)</a></li>
</ul>
<h3>Final Report</h3>
<ul>
<li><a href="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Final_report.pdf">Final Report (PDF)</a></li>
</ul>
<hr>
<h3>Advisor</h3>
<p><strong>Assoc. Prof. Dr. Gül Tokdemir</strong>
Department of Computer Engineering · Çankaya University</p>
<hr>
<h3>Team Members</h3>

Student Number | Team Member
-- | --
202111012 | Alperen Berke Çetinkaya
202211052 | Muhammed Yusuf Özcan
202211011 | Sezer Ataş
202211061 | Mete Serpil

</body></html><!--EndFragment-->
</body>
</html>## Carvis

[![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat-square)]() [![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/main/LICENSE) [![Çankaya University](https://img.shields.io/badge/Çankaya-University-CC0000?style=flat-square)](https://www.cankaya.edu.tr/) [![Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR)

*Medical Visualization in Virtual Reality · A senior capstone project at Çankaya University · CENG 407/408 · 2025–2026*

---

### Project Description

**Carvis** processes medical imaging data and converts it into highly accurate, patient-specific 3D anatomical models. These models are visualized as an interactive AR/VR simulation environment, primarily compatible with the Meta Quest 3 headset.

By utilizing both augmented and virtual reality modes, the system enables users to explore anatomical structures in realistic digital or real-world contexts, supporting applications such as **medical education**, **procedural guidance**, and **surgical planning**.

Developed using the Unity 3D game engine, the simulation provides advanced interaction features including virtual manipulation (move, rotate, scale) and real-time virtual slicing to precisely examine internal anatomical details. A clinical question-answering layer powered by a locally hosted language model lets users query the scene in natural language, while a hybrid structured report consolidates all findings into a single output.

---

### System Pipeline

![Carvis Pipeline](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/Documents/pipeline.svg)

The Carvis workflow connects seven modular components — from raw medical scan to immersive VR rendering. After mask validation, the pipeline branches into anatomical localization and clinical Q&A, which are merged into a hybrid report before being delivered to the XR layer. For a detailed walkthrough of each component, see [[3. Methodology](https://claude.ai/chat/3.-Methodology)](3.-Methodology).

---

## Documents

### Literature & Related Work

- [[1. Literature Review](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/1.-Literature-Review)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/1.-Literature-Review)
- [[Literature Review (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Literature_Review.pdf)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Literature_Review.pdf)

### Dataset Description & Preprocessing

- [[2. Dataset Description & Preprocessing](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/2.-Dataset-Description-&-Preprocessing)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/2.-Dataset-Description-&-Preprocessing)
- [[Dataset Description & Preprocessing (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Dataset_Description_%26_Preprocessing_MedVisVR.pdf)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Dataset_Description_%26_Preprocessing_MedVisVR.pdf)

### Methodology

- [[3. Methodology](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/3.-Methodology)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/wiki/3.-Methodology)
- [[Methodology Report (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Methodology_Report.pdf)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Ceng407_Methodology_Report.pdf)

### Final Report

- [[Final Report (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Final_report.pdf)](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/Final_report.pdf)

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