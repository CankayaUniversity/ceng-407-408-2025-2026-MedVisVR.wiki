<h1>METHODOLOGY REPORT</h1>
<h2>VR-Based Brain Tumor Visualization System</h2>
<p><strong>Using BraTS2020 Dataset and Meta Quest 3</strong></p>

<h3>Team Members</h3>
<ul>
  <li>Sezer Ataş</li>
  <li>Mete Serpil</li>
  <li>Muhammed Yusuf Özcan</li>
  <li>Alperen Berke Çetinkaya</li>
</ul>

<hr>

<h2>Abstract</h2>
<p>
This report is intended to present a comprehensive framework for the development of a Virtual
Reality (VR) based brain tumor visualization system. Advanced deep learning segmentation
techniques are integrated with immersive VR technology to create an interactive 3D visualization
platform for brain tumor analysis and surgical pre-planning. Multi-modal MRI data from the
BraTS2020 dataset is processed, automated tumor segmentation is performed using the nnU-Net
architecture, and the results are rendered in an immersive VR environment using the Meta Quest
3. This approach is aimed at enhancing medical education, treatment planning, and patient
communication through the intuitive 3D visualization of complex neurological structures.
</p>

<hr>

<h2>1.1 Background</h2>
<p>
Brain tumors represent one of the most challenging conditions in modern medicine, requiring
precise diagnosis and treatment planning. Traditional 2D medical imaging techniques, while
valuable, often fail to convey the complex three-dimensional spatial relationships between tumors
and surrounding brain structures. The advent of Virtual Reality (VR) technology presents a
transformative opportunity to visualize and interact with medical imaging data in ways that closely
mirror the actual anatomical reality.
</p>

<p>
The BraTS (Brain Tumor Segmentation) Challenge has established itself as the premier benchmark
for evaluating brain tumor segmentation algorithms. The BraTS2020 dataset provides multi-
parametric MRI scans including T1-weighted, T1-weighted with contrast enhancement (T1ce), T2-
weighted, and FLAIR sequences, along with expert-annotated tumor segmentation masks
distinguishing between different tumor sub-regions.
</p>

<h2>1.2 Project Objectives</h2>
<p>
This project aims to develop an end-to-end pipeline that:
</p>
<ul>
  <li>Automatically segments brain tumors from multi-modal MRI scans using state-of-the-art deep learning techniques</li>
  <li>Converts medical imaging data into formats compatible with real-time 3D rendering engines</li>
  <li>Renders the composite brain model in an immersive VR environment using Meta Quest 3</li>
  <li>Provides intuitive interaction mechanisms for exploring and analyzing tumor characteristics in VR</li>
</ul>

<h2>1.3 Significance</h2>
<p>
Enhanced Spatial Understanding: VR enables clinicians to perceive tumor location, size, and
relationship to critical brain structures in true 3D space, improving surgical planning and risk
assessment.
</p>
<p>
Improved Patient Communication: Patients and families can better understand their condition
through intuitive, immersive visualization rather than abstract 2D scans.
</p>
<p>
Medical Education: Medical students and residents can explore realistic tumor cases in a risk-free,
interactive environment.
</p>
<p>
Reproducibility and Automation: The automated segmentation pipeline ensures consistent,
reproducible results across different cases and operators.
</p>

<hr>

<h2>2. Part I: Brain Tumor Segmentation and Processing</h2>

<h3>2.1 Dataset: BraTS2020</h3>
<p>
The BraTS2020 dataset serves as the foundation for our tumor segmentation component. This
dataset contains multi-institutional, multi-parametric MRI scans of glioblastoma and lower-grade
glioma patients.
</p>
<ul>
  <li>Imaging Modalities: Four MRI sequences per patient (T1, T1ce, T2, FLAIR)</li>
  <li>Volume Dimensions: 240×240×155 voxels</li>
  <li>Voxel Resolution: 1mm³ isotropic resolution</li>
  <li>Annotation Labels: 0 (background), 1 (necrotic/non-enhancing tumor core), 2 (peritumoral
edema), 4 (enhancing tumor)</li>
  <li>Pre-processing: Skull-stripped, co-registered to the same anatomical template, and interpolated to
the same resolution</li>
</ul>

<h3>2.2 Tumor Segmentation: nnU-Net Architecture</h3>
<p>
The nnU-Net (no-new-Net) deep learning framework is employed for automated tumor
segmentation. This architecture is widely recognized as the state-of-the-art standard in biomedical
image segmentation, having consistently demonstrated superior performance and robustness across
diverse datasets, including the BraTS benchmarks.
</p>

<h4>2.2.1 Architecture Overview</h4>
<p>
nnU-Net is a self-configuring semantic segmentation method that automatically adapts to new
datasets. The architecture is based on the U-Net encoder-decoder structure with the following key
components:
</p>

<ul>
  <li>Encoder Path:Progressive downsampling through convolutional blocks to capture semantic
features at multiple scales</li>
  <li>Decoder Path: Symmetric upsampling path with skip connections to recover spatial resolution</li>
  <li>Skip Connections: Direct connections between encoder and decoder at matching resolutions to
preserve fine-grained spatial information</li>
  <li>Deep Supervision: Auxiliary outputs at multiple decoder levels to improve gradient flow during
training</li>
</ul>

<h4>2.2.2 Input Processing</h4>
<p>
The model processes all four MRI modalities simultaneously as a 4-channel input volume. Pre-
processing steps include:
</p>

<p>
Data Preparation:
</p>
<ul>
  <li>Loading of all four MRI sequences</li>
  <li>Z-score normalization</li>
  <li>Resampling</li>
  <li>Padding/Cropping</li>
</ul>

<h4>2.2.3 Inference and Output</h4>
<p>
The inference process is executed using the following command structure:
</p>

<pre>
nnUNetv2_predict -i imageTsv/ -o predictions/ -d 500 -c 3d_fullres -f 0
</pre>
<p>
where parameters specify input directory (-i), output directory (-o), dataset ID (-d), configuration
(-c), and fold (-f).
</p>
<p>
Output Characteristics:
</p>
<ul>
  <li>Format: 3D segmentation masks in NIfTI format</li>
  <li>Labels: Multi-class segmentation distinguishing necrotic core (Label 1), edema (Label 2), and
enhancing tumor (Label 4)</li>
  <li>Dimensions: Matches input dimensions (240×240×155 voxels)</li>
  <li>Preservation: Maintains tumor morphology and regional structure as captured in the original
patient scan</li>
</ul>



<h3>2.3 Brain Tissue Detection in Prototype</h3>
<p>
To integrate the segmented tumor into a standardized visualization environment, a brain prototype
(dummy brain model) is utilized. This prototype serves as the anatomical reference into which
patient-specific tumor data is integrated.
</p>

<h4>2.3.1 Prototype Characteristics</h4>
<p>
The brain prototype is a standardized anatomical model representing average brain structure. Key
properties include:
</p>
<ul>
  <li>Anatomical Accuracy: Based on averaged MRI data from subjects</li>
  <li>Standard Space: Aligned to a common coordinate system for consistent spatial referencing</li>
  <li>Tissue Segmentation: Pre-segmented into gray matter, white matter, and cerebrospinal fluid
regions</li>
  <li>NIfTI format: NIfTI (.nii) format for compatibility with medical imaging tools</li>
</ul>

<h4>2.3.2 Brain Tissue Extraction Method</h4>
<p>
We employ Otsu thresholding combined with morphological operations to extract brain tissue from
the prototype. This classical computer vision approach provides robust tissue detection without
requiring deep learning models.
</p>
<ul>
  <li>1. Image Loading: Load the brain prototype in NIfTI format</li>
  <li>2. Intensity Normalization: Standardize intensity values to a common range</li>
  <li>3. Otsu Thresholding: Automatically determine optimal threshold to separate brain tissue from
background based on intensity histogram bimodality</li>
  <li>4. Morphological Operations: Apply erosion and dilation to remove noise and fill small gaps</li>
  <li>5. Connected Component Analysis: Identify and retain the largest connected component as brain
tissue</li>
  <li>6. Binary Mask Generation: Create a binary mask delineating brain tissue regions</li>
</ul>

<h3>2.4 Spatial Alignment and Integration</h3>
<p>
A critical step in creating realistic visualizations is accurately aligning the patient-specific tumor
mask with the brain prototype. This process ensures that the tumor appears in anatomically
plausible locations within the prototype brain.
</p>

<h4>2.4.1 Spatial Registration Methodology</h4>
<p>
We implement a rigid transformation approach that preserves tumor morphology while
repositioning it within the prototype brain. This method balances anatomical accuracy with
computational efficiency.
</p>

<p>Method: Center-of-Mass Alignment</p>
<p>
The alignment process is based on computing and matching the centers of mass (CoM) of both the
tumor and the brain prototype:
Step 1 - Compute Brain Center:
brain_center = center_of_mass(brain_tissue)
This calculates the geometric center of the brain prototype by averaging the coordinates of all brain
tissue voxels.
Step 2 - Compute Tumor Center:
tumor_center = center_of_mass(tumor_mask)
This determines the geometric center of the segmented tumor volume.
Step 3 - Calculate Shift Vector:
shift_vector = brain_center - tumor_center
The shift vector represents the translation needed to move the tumor from its original position to
the center of the prototype brain.
Step 4 - Apply Rigid Transformation:
aligned_mask = shift(tumor_mask, shift_vector)
The tumor mask is translated using the shift vector, maintaining its original shape and internal
structure.
</p>

<h4>2.4.2 Rationale for Rigid Transformation</h4>
<p>The choice of rigid transformation (translation only, no rotation or scaling) is justified by several
factors:
Morphology Preservation: Rigid transformations preserve the exact shape and size of the tumor as
extracted from the patient scan, maintaining clinical accuracy.
Visualization Priority: For educational and patient communication purposes, preserving tumor
morphology is more important than achieving perfect anatomical registration.
Trade-offs: While more sophisticated deformable registration methods (such as Advanced
Normalization Tools - ANTs, or SimpleElastix) would provide better anatomical fit, they come
with significantly higher computational costs and risk distorting tumor characteristics. These
advanced methods would be more appropriate for surgical planning applications where precise
anatomical correspondence is critical.
</p>

<h3>2.5 Positioning Tumor to Brain Tissue</h3>
<p>
After spatial alignment, the tumor mask is constrained to appear only within brain tissue regions of
the prototype. This step ensures anatomical plausibility by preventing tumor voxels from appearing
in non-brain areas.

Implementation:
</p>
<pre>
mask_constrained = mask_aligned * brain_mask
</pre>
<p>
This element-wise multiplication ensures that only voxels that are both part of the tumor and within
brain tissue are retained in the final mask.
</p>
<h3>2.6 Intensity Enhancement for Visualization</h3>
<p>
To maximize tumor visibility in volume rendering, we apply region-specific intensity
enhancement. This technique mimics the appearance of contrast-enhanced MRI where active tumor
regions accumulate gadolinium and appear bright.
</p>
<h4>2.6.1 Multi-Region Enhancement Strategy</h4>
<p>
Different tumor sub-regions are enhanced with varying intensities to reflect their biological
characteristics and improve visual discrimination:
</p>

<h4>2.6.2 Justification</h4>
<p>The extreme contrast (4x maximum intensity for enhancing tumor) ensures that tumor regions are
clearly distinguishable in volume rendering, mimicking the appearance of contrast-enhanced MRI
where gadolinium accumulation creates bright signals in active tumor tissue. This enhancement is
critical for effective visualization in VR, where depth perception and spatial relationships must be
immediately apparent.</p>

<h3>2.7 Multi-Scale Boundary Blending</h3>

<h4>2.7.1 Rationale</h4>
<p>Biologically plausible tumor infiltration modeling</p>

<h4>2.7.2 Figure Example (Segmentation Presentation)</h4>
<!-- IMAGE -->

<hr>

<h2>3. Part II: VR Integration and Visualization</h2>

<h3>3.1 Data Format Conversion</h3>

<h4>3.1.1 RAW Volume Format</h4>
<ul>
  <li>Load NIfTI volume</li>
  <li>Normalize intensities</li>
  <li>Flatten and export</li>
</ul>

<h3>3.2 Unity Integration</h3>

<h4>3.2.1 UnityVolumeRendering Plugin</h4>
<p>GPU-accelerated volume rendering</p>

<h4>3.2.2 Transfer Function Design</h4>
<p>Intensity-to-color and opacity mapping</p>

<h4>3.2.3 Scene Setup</h4>
<ul>
  <li>XR Camera Rig</li>
  <li>Volume Object</li>
  <li>Lighting and Interaction</li>
</ul>

<h4>3.2.4 Figure Example (Scene Image)</h4>
<!-- IMAGE -->

<h3>3.3 Meta Quest 3 VR Implementation</h3>

<h4>3.3.1 Hardware Specifications (Meta Quest 3)</h4>
<ul>
  <li>Display: 2064×2208 per eye</li>
  <li>Processor: Snapdragon XR2 Gen 2</li>
  <li>RAM: 8GB</li>
</ul>

<h4>3.3.2 Development Environment Setup</h4>
<p>Unity, Meta XR SDK, Android Build Support</p>

<h4>3.3.3 Interaction Design</h4>
<ul>
  <li>Object grabbing</li>
  <li>Scaling</li>
  <li>Volumetric slicing</li>
</ul>

<hr>

<h2>4. System Architecture</h2>

<h3>4.1 Overall Pipeline Architecture</h3>
<p>Four-stage processing pipeline</p>

<h4>4.1.1 Pipeline Flowchart</h4>
<!-- IMAGE -->

<h3>4.2 Technology Stack</h3>
<ul>
  <li>Python, PyTorch, nnU-Net</li>
  <li>Unity, C#, Meta XR SDK</li>
  <li>Meta Quest 3</li>
</ul>

<hr>

<h2>5. Conclusion</h2>

<h3>5.1 Summary of Methodology</h3>
<p>End-to-end VR-based medical visualization pipeline</p>

<h3>5.2 Key Innovations</h3>
<ul>
  <li>End-to-End Automation</li>
  <li>Ultra-Visible Enhancement</li>
  <li>Multi-Scale Blending</li>
  <li>Standalone VR Deployment</li>
</ul>

<h3>5.3 Expected Impact</h3>
<p>Medical education, patient communication, and clinical workflow enhancement</p>

<hr>

<h2>References</h2>
<ol style="list-style-type:none; padding-left:0;">

<li>[1] Isensee, F., Jaeger, P. F., Kohl, S. A., Petersen, J., & Maier-Hein, K. H. (2021).
<strong>nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation.</strong>
Nature Methods, 18(2), 203–211.
</li><br>

<li>[2] Menze, B. H., Jakab, A., Bauer, S., et al. (2015).
<strong>The Multimodal Brain Tumor Image Segmentation Benchmark (BRATS).</strong>
IEEE Transactions on Medical Imaging, 34(10), 1993–2024.
</li><br>

<li>[3] Bakas, S., Akbari, H., Sotiras, A., et al. (2017).
<strong>Advancing The Cancer Genome Atlas glioma MRI collections with expert segmentation labels and radiomic features.</strong>
Scientific Data, 4, 170117.
</li><br>

<li>[4] Unity Technologies. (2023).
<strong>Unity Real-Time Development Platform.</strong>
Retrieved from https://unity.com
</li><br>

<li>[5] Meta Platforms, Inc. (2024).
<strong>Meta Quest 3 Technical Specifications.</strong>
Retrieved from https://www.meta.com/quest/quest-3/
</li><br>

<li>[6] Anwar, M., et al. (2023).
<strong>Brain Tumor Segmentation in Multimodal MRI Using U-Net Layered Structure.</strong>
Computers, Materials & Continua, 74(3), 5267–5281.
</li><br>

<li>[7] Wang, Z., Zhang, Z., Liu, J., & Yi, X. (2023).
<strong>Research on Segmentation Method of Brain Tumor Image Based on Deep Learning.</strong>
2023 3rd International Conference on Electronic Information Engineering and Computer Science (EIECS), 118–122.
</li><br>

<li>[8] Yan, B. B., et al. (2022).
<strong>MRI Brain Tumor Segmentation Using Deep Encoder-Decoder Convolutional Neural Networks.</strong>
In: Crimi, A., Bakas, S. (eds) Brainlesion 2021.
Lecture Notes in Computer Science, vol 12963. Springer, Cham.
</li><br>

<li>[9] Zhang, F., Sun, Z., & Wang, T. (2022).
<strong>Brain Modeling for Surgical Training on the Basis of Unity 3D.</strong>
In: Artificial Intelligence and Robotics (ISAIR 2022),
Communications in Computer and Information Science, vol 1701. Springer, Singapore.
</li><br>

<li>[10] Gore, H., Chaskar, U., Borotikar, B., & Bhole, K. (2024).
<strong>Medical Image Visualization using Augmented Reality.</strong>
2nd DMIHER International Conference on Artificial Intelligence in Healthcare, Education and Industry (IDICAIEI).
</li><br>

<li>[11] Abidin, A. Z., Naqvi, R. A., Haider, A., Kim, D. Y., Jeong, J. W., & Lee, S. W. (2024).
<strong>Recent deep learning-based brain tumor segmentation models using multi-modality MRI: a prospective survey.</strong>
Frontiers in Bioengineering and Biotechnology, 12, 1392807.
</li><br>

<li>[12] Queisner, M., & Eisenträger, K. (2024).
<strong>Surgical planning in virtual reality: a systematic review.</strong>
Journal of Medical Imaging, 11(6), 062603.
</li><br>

<li>[13] Ahsan, R., Shahzadi, I., Najeeb, F., & Omer, H. (2024).
<strong>Brain tumor detection and segmentation using deep learning.</strong>
Magnetic Resonance Materials in Physics, Biology and Medicine, 38(1), 13–22.
</li><br>

<li>[14] Hoebel, K. V., Patel, J. B., Beers, A. L., et al. (2024).
<strong>A review of deep learning for brain tumor analysis in MRI.</strong>
npj Precision Oncology, 8, 5.
</li><br>

<li>[15] Peng, M. J., Chen, H. Y., Leung, F., et al. (2024).
<strong>Virtual reality-based surgical planning simulator for tumorous resection in FreeForm Modeling.</strong>
Quantitative Imaging in Medicine and Surgery, 14(2), 2060–2068.
</li><br>

<li>[16] Ujiie, H., Kato, T., Hu, H. P., et al. (2024).
<strong>Developing a Virtual Reality Simulation System for Preoperative Planning of Robotic-Assisted Thoracic Surgery.</strong>
Applied Sciences, 14(3), 973.
</li><br>

<li>[17] Bakhuis, W., Sadeghi, A. H., Moes, I., et al. (2023).
<strong>Preparing for the future of cardiothoracic surgery with virtual reality simulation and surgical planning: a narrative review.</strong>
Shanghai Chest, 7, 27.
</li><br>

<li>[18] Kersten-Oertel, M., Chen, S. J., Drouin, S., Sinclair, D. S., & Collins, D. L. (2019).
<strong>Virtual interaction and visualisation of 3D medical imaging data with VTK and Unity.</strong>
Healthcare Technology Letters, 6(1), 1–6.
</li><br>

<li>[19] Zhang, Y., Tang, W., Chen, S., et al. (2023).
<strong>Online view enhancement for exploration inside medical volumetric data using virtual reality.</strong>
Computers in Biology and Medicine, 163, 107193.
</li><br>

<li>[20] Khan, M. F., Iftikhar, A., Anwar, H., & Ramay, S. A. (2024).
<strong>Brain Tumor Segmentation and Classification using Optimized Deep Learning.</strong>
Journal of Computing & Biomedical Informatics, 7(01), 632–640.
</li>

</ol>

