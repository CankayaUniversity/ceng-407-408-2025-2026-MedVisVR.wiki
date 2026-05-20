# Poster

![CARVIS Project Poster](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/poster-full.png)

---

# CARVIS — Project Poster

**Clinical Anatomical Rendering & Visualization Intelligent System**

Alperen Berke Çetinkaya · Muhammed Yusuf Özcan · Sezer Ataş · Mete Serpil

Advisor: Gül Tokdemir | Çankaya University · Dept. of Computer Engineering

---

## The Problem

Medical imaging workflows are often fragmented: segmentation, measurement, reporting, and case review are handled in separate tools, creating context-switching, weak traceability, and privacy concerns with cloud-based services. Clinicians also rely on 2D CT and MRI slices, which are hard to interpret and limit spatial understanding. CARVIS addresses these gaps with an integrated, offline workflow that produces 3D segmentations and enables volume rendering of MRI and CT data on Meta Quest 3, providing measurable, explainable, and patient-specific clinical insights in an immersive 3D environment.

## Our Solution

CARVIS is an offline platform that enables the generation and examination of patient-specific 3D digital twins of organs through VR goggles, with AI-supported reporting. From NIfTI/DICOM inputs, it performs nnU-Net-based 3D segmentation, lesion-centric volumetrics, and atlas-backed anatomical localization. Findings are delivered through a case-specific, evidence-linked Clinical Q&A system and automatically generated structured reports. All outputs are visualized in 3D on Meta Quest 3 via volume rendering, enabling an immersive case review. All processing runs locally, with no cloud transfer.

## System Workflow

The CARVIS pipeline runs end to end on a single offline machine. A NIfTI or CT case goes through nnU-Net inference and segmentation, then lesion metrics and a region map are computed, a structured report is drafted, and the final result is rendered in 3D on Meta Quest 3.

![Figure 5. System Workflow.](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/system-workflow.jpg)

*Figure 5. System Workflow.*

The diagram shows the two entry points of the system. The **imaging branch** starts from an MRI/CT case, loads the case context, and runs segmentation (pre-process, nnU-Net inference, post-process). If the produced mask is not valid the run ends in **Reject**; otherwise it continues to metrics and region mapping, report generation, and the final report/evidence output, which can then be opened in the Unity XR Viewer. When region confidence is low, the wording of the report is softened before output. The **QA branch** starts from a user question, classifies and retrieves case-specific evidence, and either returns a **Grounded** answer with evidence and confidence, or hits a **Guardrail** that deflects high-risk topics. Both branches read from a shared patient data store (Patient ID, age, gender, scan date, modality).

## Technology Used

- **Desktop App:** React 18, Electron, FastAPI, Pydantic, Python
- **Segmentation:** nnU-Net v2-v1, SimpleITK, PyDICOM, Nibabel, NumPy, Nilearn, Harvard-Oxford Atlas
- **Q&A & Report Generation:** Qwen 2.5 (GGUF) via llama.cpp, RapidFuzz, PySpellChecker, OpenAI-compatible local inference endpoint
- **Unity / VR:** Meta XR Tools, adb, Unity Volume Rendering (mlavik1)

## Results

CARVIS was evaluated on BraTS 2020 brain MRI cases, with preliminary liver and lung CT tests. It consistently generated patient-specific lesion volumetrics, lesion counts, maximum diameter, atlas-backed localization, structured report drafts, and evidence-linked Clinical Q&A outputs, all successfully visualized in 3D on Meta Quest 3 via volume rendering. Internal evaluation showed complete report sections, traceable answers, and no unsupported clinical claims under the project's groundedness checks. These results demonstrate a coherent offline pipeline for segmentation-based tumor case analysis, without claiming clinical diagnostic accuracy.

## Conclusion

CARVIS demonstrates a coherent offline platform that turns MRI and CT segmentation outputs into measurable, anatomically localized, and explainable patient-specific clinical artifacts. By combining 3D segmentation, quantitative metrics, structured reporting, evidence-linked Clinical Q&A, and immersive 3D visualization on Meta Quest 3 in a single local runtime, the platform provides a strong foundation for future clinical validation, expanded organ coverage, PACS integration, and multimodal imaging support.

## Contributors

We thank our advisor Gül Tokdemir for her guidance and the Çankaya University Dept. of Computer Engineering for academic support.

---

## Figures

![Figure 1](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/mri-ct-tumor-viewers.png)

*Figure 1. Brain MRI and liver CT viewers with tumor overlays.*

![Figure 2](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/carvis-xr-demo.png)

*Figure 2. CARVIS XR demo.*

![Figure 3](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/lung-tumor-3d-mesh-ct.png)

*Figure 3. 3D mesh and CT viewers of lung tumor.*

![Figure 4](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/clinical-report-references.png)

*Figure 4. Clinical report with evidence-based references.*

![Figure 5](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/system-workflow.jpg)

*Figure 5. System Workflow.*

![Figure 6](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/quest3-xr-slicing-plane.png)

*Figure 6. Meta Quest 3 XR view with slicing plane.*

![Figure 7](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/documents/advisor-and-team.png)

*Figure 7. Advisor & Team.*

---

*Scan the QR code on the poster for full project resources.*
