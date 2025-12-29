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
<h2>Contents</h2>
<p>Abstract........................................................................................................................4</p>
<p>  1.1 Background .............................................................................................................. 5</p>
<p>  1.2 Project Objectives ...................................................................................................... 5</p>
<p>  1.3Significance.............................................................................................................. 5</p>
<p>2. Part I: Brain Tumor Segmentation and Processing ............................................................................ 6</p>
<p>  2.1 Dataset: BraTS2020....................................................................................................... 6</p>
<p>  2.2 Tumor Segmentation: nnU-Net Architecture ................................................................................ 6</p>
<p>      2.2.1 Architecture Overview ............................................................................................. 6</p>
<p>      2.2.2 Input Processing .................................................................................................. 7</p>
<p>      2.2.3 Inference and Output .............................................................................................. 7</p>
<p>  2.3 Brain Tissue Detection in Prototype ..................................................................................... 7</p>
<p>      2.3.1 Prototype Characteristics ......................................................................................... 7</p>
<p>      2.3.2 Brain Tissue Extraction Method .................................................................................... 8</p>
<p>  2.4 Spatial Alignment and Integration ....................................................................................... 8</p>
<p>      2.4.1 Spatial Registration Methodology .................................................................................. 8</p>
<p>      2.4.2 Rationale for Rigid Transformation ................................................................................ 9</p>
<p>  2.5 Positioning Tumor to Brain Tissue ....................................................................................... 9</p>
<p>  2.6 Intensity Enhancement for Visualization ................................................................................ 10</p>
<p>      2.6.1 Multi-Region Enhancement Strategy ................................................................................ 10</p>
<p>      2.6.2 Justification..................................................................................................... 10</p>
<p>  2.7 Multi-Scale Boundary Blending .......................................................................................... 10</p>
<p>      2.7.1 Rationale......................................................................................................... 10</p>
<p>      2.7.2 Figure Example (Segmentation Presentation) ....................................................................... 11</p>
<p>3. Part II: VR Integration and Visualization ................................................................................. 11</p>
<p>  3.1 Data Format Conversion.................................................................................................. 11</p>
<p>      3.1.1 RAW Volume Format ................................................................................................ 11</p>
<p>  3.2 Unity Integration....................................................................................................... 12</p>
<p>      3.2.1 UnityVolumeRendering Plugin ...................................................................................... 12</p>
<p>      3.2.2 Transfer Function Design ......................................................................................... 16</p>
<p>      3.2.3 Scene Setup ...................................................................................................... 16</p>
<p>      3.2.4 Figure Example (Scene Image) ..................................................................................... 17</p>
<p>  3.3 Meta Quest 3 VR Implementation ......................................................................................... 17</p>
<p>      3.3.1 Hardware Specifications (Meta Quest 3) ........................................................................... 17</p>
<p>      3.3.2 Development Environment Setup .................................................................................... 18</p>
<p>      3.3.3 Interaction Design ............................................................................................... 18</p>
<p>4. System Architecture ....................................................................................................... 19</p>
<p>  4.1 Overall Pipeline Architecture .......................................................................................... 19</p>
<p>      4.1.1 Pipeline Flowchart ............................................................................................... 20</p>
<p>  4.2 Technology Stack ....................................................................................................... 21</p>
<p>5. Conclusion ................................................................................................................ 22</p>
<p>  5.1 Summary of Methodology ................................................................................................. 22</p>
<p>  5.2 Key Innovations .........................................................................................................22</p>
<p>  5.3 Expected Impact ........................................................................................................ 23</p>
<p>References.....................................................................................................................24</p>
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
<p>The proposed system offers several significant advantages over traditional visualization methods:</p>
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
<p>Dataset Characteristics:</p>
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
  <li>Loading of all four MRI sequences (FLAIR, T1, T1ce, T2) from the BraTS validation set</li>
  <li>Intensity normalization: Z-score normalization per modality to standardize intensity distributions</li>
  <li>Resampling: Ensuring consistent voxel spacing across all modalities</li>
  <li>Padding/Cropping: Adjusting volumes to network-compatible dimensions</li>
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
tumor and the brain prototype:</p>
<p>Step 1 - Compute Brain Center:</p>
<pre>brain_center = center_of_mass(brain_tissue)</pre>
<p>This calculates the geometric center of the brain prototype by averaging the coordinates of all brain
tissue voxels.</p>
<p>Step 2 - Compute Tumor Center:</p>
<pre>tumor_center = center_of_mass(tumor_mask)</pre>
<p>This determines the geometric center of the segmented tumor volume.</p>
<p>Step 3 - Calculate Shift Vector:</p>
<pre>shift_vector = brain_center - tumor_center</pre>
<p>The shift vector represents the translation needed to move the tumor from its original position to
the center of the prototype brain.</p>
<p>Step 4 - Apply Rigid Transformation:</p>
<pre>aligned_mask = shift(tumor_mask, shift_vector)</pre>
<p>The tumor mask is translated using the shift vector, maintaining its original shape and internal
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

![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo9.png)



<h4>2.6.2 Justification</h4>
<p>The extreme contrast (4x maximum intensity for enhancing tumor) ensures that tumor regions are
clearly distinguishable in volume rendering, mimicking the appearance of contrast-enhanced MRI
where gadolinium accumulation creates bright signals in active tumor tissue. This enhancement is
critical for effective visualization in VR, where depth perception and spatial relationships must be
immediately apparent.</p>

<h3>2.7 Multi-Scale Boundary Blending</h3>
<p>
To create smooth, realistic transitions between tumor and brain tissue, we implement multi-scale
Gaussian blending. This approach prevents sharp, artificial-looking boundaries that would detract
from visualization quality.
</p>

<h4>2.7.1 Rationale</h4>
<p>This multi-scale approach prevents sharp artificial boundaries while mimicking realistic tumor
infiltration patterns. Glioblastoma cells diffusely invade surrounding tissue rather than forming
discrete borders, and our blending algorithm recreates this biological characteristic. The varying
scales capture both fine-detail infiltration (small σ) and broader transition zones (large σ),
producing visually convincing and biologically plausible results.</p>

<h4>2.7.2 Figure Example (Segmentation Presentation)</h4>

![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo1.png)


<hr>

<h2>3. Part II: VR Integration and Visualization</h2>
<p>
The second major component of the project involves converting the processed medical imaging
data into a format suitable for real-time 3D rendering and implementing an immersive VR
visualization system using Unity and Meta Quest 3.
</p>
<h3>3.1 Data Format Conversion</h3>
<p>
Medical imaging data from Part I exists in NIfTI format (.nii), which is not directly compatible
with real-time 3D engines. We must convert this volumetric data into formats that Unity can
efficiently load and render.
</p>

<h4>3.1.1 RAW Volume Format</h4>
<p>
RAW format represents volumetric data as a continuous stream of voxel values without
compression or metadata. This simple format is ideal for direct GPU upload and volume rendering.
Conversion Process:
1. Load NIfTI Volume: Read the composite brain-with-tumor volume generated in Part I using
nibabel library
2. Normalize Intensity: Scale voxel values to 0-255 range (8-bit unsigned integers) for efficient
storage and rendering
3. Extract Voxel Array: Obtain the raw numpy array representing the 3D volume
4. Flatten and Export: Serialize the 3D array to a 1D byte stream and write to .raw file
</p>


<h3>3.2 Unity Integration</h3>

<h4>3.2.1 UnityVolumeRendering Plugin</h4>
<p>Unity integration for this project is accomplished using the UnityVolumeRendering open-source
plugin developed by Matias Lavik (mlavik1). This comprehensive volume rendering solution is
specifically designed for medical imaging applications and provides robust support for multiple
medical imaging formats including NIfTI (.nii), DICOM, NRRD, and RAW formats.
The UnityVolumeRendering plugin represents a mature, production-ready solution with over 520
stars on GitHub and active maintenance. It implements GPU-accelerated ray marching shaders
optimized for real-time volume rendering, making it ideal for AR applications where performance
is critical. The plugin has been successfully deployed in various medical visualization projects and
educational applications, demonstrating its reliability and effectiveness.</p>
<p>
Key Features and Capabilities:
Native NIfTI Support: The plugin includes built-in importers for NIfTI-1 format (.nii and .nii.gz),
which is the output format from our processing pipeline. This eliminates the need for manual format
conversion and allows direct loading of the composite brain volumes generated in Part I.
</p>

![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo2.png)


<p>
Multiple Rendering Modes: The plugin supports three primary rendering techniques that can be
toggled in real-time:
</p>
<ul>
  <li>Direct Volume Rendering (DVR): Uses 1D or 2D transfer functions to map voxel intensity to
color and opacity, enabling detailed visualization of different tissue types and tumor regions.</li>
</ul>

![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo3.png)


<ul>
  <li>Maximum Intensity Projection (MIP): Projects the maximum intensity along each ray, useful
for highlighting bright structures like contrast-enhanced tumors.</li>
</ul>

![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo4.png)

<ul>
  <li>Isosurface Rendering: Renders surfaces at specific intensity thresholds, similar to traditional
mesh-based rendering but computed directly from volume data.</li>
</ul>

![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo5.png)


<p>
Transfer Function Editor: Interactive editors for both 1D and 2D transfer functions allow real-time
adjustment of visualization parameters. The 1D transfer function maps intensity to color and
opacity using an intuitive curve editor, while the 2D transfer function additionally considers
gradient magnitude to distinguish surfaces from homogeneous regions. This enables fine-tuned
control over how tumor sub-regions appear in the visualization.
</p>

![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo6.png)


<p>
VR Compatibility: The plugin is fully compatible with Unity's XR framework and has been tested
with various VR headset Meta Quest 3. For Quest 3 deployment, the plugin requires setting the
stereo rendering mode to 'multi-pass' in Unity's XR settings to ensure proper stereoscopic
rendering.

Advanced Rendering Features:
</p>
<ul>
  <li>Lighting and Shadows: Optional gradient-based lighting calculations provide depth cues and
enhance 3D perception. Shadow volumes can be enabled for more realistic rendering, though
at higher computational cost.</li>
  <li>Cubic Interpolation: Hardware-accelerated trilinear or tricubic interpolation of the 3D volume
texture ensures smooth rendering without visible voxel artifacts.</li>
  <li>Early Ray Termination: Optimization technique that stops ray marching when accumulated
opacity exceeds a threshold, significantly improving performance for opaque structures.</li>
  <li>Depth Writing: Proper depth buffer integration allows volume-rendered objects to correctly
occlude and be occluded by other 3D geometry in the scene.
</li>
</ul>

<p>
Data Pipeline Integration:

Integration Strategy to mitigate the computational overhead associated with parsing raw medical
data on a mobile standalone headset, the proposed pipeline decouples data processing from
visualization. All data acquisition and manipulation tasks are offloaded to a high-performance PC
environment.
PC-Based Preprocessing (Host Environment) Raw NIfTI volumes are imported and processed
exclusively within a desktop environment (via the Unity Editor or a dedicated companion
application). This stage facilitates comprehensive preprocessing, including the modulation of
transfer functions, volumetric cropping, and the refinement of segmentation masks. By leveraging
the superior processing capabilities of a desktop workstation, this approach ensures the efficient
handling of complex data conversion and scene configuration tasks prior to deployment.
Meta Quest 3 Deployment and Visualization Following optimization on the host PC, the finalized
3D assets are transferred to the Meta Quest 3 hardware. The Head-Mounted Display (HMD)
application is architected strictly for the rendering and interactive visualization of these pre-
processed volumes. Consequently, the device is relieved of resource-intensive runtime file I/O and
NIfTI parsing operations, thereby guaranteeing high-fidelity visualization and stable frame rates
during the clinical review process.
</p>

<h4>3.2.2 Transfer Function Design</h4>
<p>Transfer functions map volumetric data intensities to visual properties (color and opacity). Proper
transfer function design is critical for effective visualization of different tissue types and tumor
regions.</p>


<h4>3.2.3 Scene Setup</h4>
<p>Unity Scene Components:</p>
<ol>
  <li>VR Camera Rig: XR Interaction Toolkit camera rig configured for Meta Quest 3</li>
  <li>Volume Object: GameObject containing the loaded brain volume with volume renderer
component</li>
  <li>Lighting: Directional light for surface illumination of UI elements and spatial reference</li>
  <li>Interaction Components: Ray interactors for hand controllers enabling object manipulation</li>
</ol>

<h4>3.2.4 Figure Example (Scene Image)</h4>

![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo7.png)


<h3>3.3 Meta Quest 3 VR Implementation</h3>
<p>
Meta Quest 3 is a standalone VR headset offering high-resolution displays, inside-out tracking, and
powerful mobile processing. Its standalone nature eliminates the need for external computers or
sensors, making it ideal for portable medical visualization applications.
</p>

<h4>3.3.1 Hardware Specifications (Meta Quest 3)</h4>
<ul>
  <li>Display: Dual LCD panels, 2064×2208 pixels per eye, 120Hz refresh rate</li>
  <li>Processor: Qualcomm Snapdragon XR2 Gen 2</li>
  <li>RAM: 8GB LPDDR5</li>
  <li>Tracking: Inside-out 6DOF tracking with 4 wide-angle cameras</li>
  <li>Controllers: Touch Plus controllers with haptic feedback</li>
  <li>Field of View: 110° horizontal, 96° vertical</li>
</ul>

<h4>3.3.2 Development Environment Setup</h4>
<p>Required Software and SDKs:</p>

<ol>
  <li>Unity 6000.0.6 LTS or later (Long Term Support version for stability)</li>
  <li>Meta XR SDK: Official Unity package providing Quest-specific features</li>
  <li>XR Interaction Toolkit: Unity's cross-platform VR framework</li>
  <li>Android Build Support: Required for deploying to Quest's Android-based OS</li>
  <li>Meta Quest Developer Hub: For wireless deployment and debugging</li>
</ol>

<p>Configuration Steps:</p>

<ol>
  <li>Install Unity with Android build support</li>
  <li>Import Meta XR Tools package from Unity Asset Store</li>
  <li>Configure project settings: Set platform to Android, set minimum API level to Android 10</li>
  <li>Configure Oculus as active XR runtime</li>
  <li>Enable developer mode on Quest 3 headset</li>
  <li>Connect headset via USB or WiFi for deployment</li>
</ol>





<h4>3.3.3 Interaction Design</h4>
<p>VR interaction mechanisms must be intuitive and comfortable for extended use. We implement the
following interaction paradigms:

Navigation and Manipulation:</p>
<ul>
  <li>Object Grabbing: Direct hand or controller interaction to grab, rotate, and scale the brain volume</li>
  <li>Scaling: Pinch gesture or button-based scaling to zoom in/out on regions of interest</li>
</ul>
<p>Visualization Controls:</p>

<ul>
  <li>Volumetric Slicing: Dynamic cross-sectioning mechanism to visualize internal anatomical
structures and pathologies.</li>
  <li>Measurement Tools: Distance measurement between points for quantitative analysis</li>
</ul>

<hr>

<h2>4. System Architecture</h2>

<h3>4.1 Overall Pipeline Architecture</h3>
<p>The complete system consists of four main processing stages that transform raw MRI data into an
immersive VR experience:

Stage 1: Tumor Extraction (nnU-Net)</p>
<ul>
  <li>Input: BraTS Patient MRI (4 modalities: FLAIR, T1, T1ce, T2)</li>
  <li>Process: nnU-Net 3D Segmentation</li>
  <li>Output: Tumor mask with labels (0=background, 1=necrotic core, 2=edema, 4=enhancing tumor)</li>
</ul>

<p>Stage 2: Template Preparation</p>
<ul>
  <li>Input: Brain template (dummy.nii)</li>
  <li>Process: Brain tissue detection using Otsu thresholding and morphological operations</li>
  <li>Output: Binary brain mask delineating tissue regions</li>
</ul>
<p>Stage 3: Integration</p>
<ul>
  <li>Inputs: Tumor mask from Stage 1, Brain mask from Stage 2</li>
  <li>Sub-processes:</li>
</ul>
<p>
   - Resize tumor mask to match template dimensions
   - Align tumor center to brain center (CoM-based rigid registration)
   - Constrain tumor to brain tissue regions
   - Perform multi-scale Gaussian boundary blending
</p>
<ul>
  <li>Output: Composite brain volume with integrated synthetic tumor</li>
</ul>
<p>Stage 4: Output Generation</p>
<ul>
  <li>Input: Composite volume from Stage 3</li>
  <li>Processes:</li>
</ul>
<p>
   - Save as NIfTI format for medical imaging applications
   - Convert to RAW format for Unity import
   - Generate preview images (2D slices)
   - Export quality metrics
</p>
<ul>
  <li>Outputs: .nii file, .raw file, metadata.txt, preview images</li>
</ul>



<h4>4.1.1 Pipeline Flowchart</h4>
![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-MedVisVR/blob/Documents/methodology_photo8.png)

<ul>
   <li>Start: The workflow begins here.</li>
   <li>Load .nii brain MRI dataset: The system loads the raw medical brain scans in the NIfTI
   (.nii) file format.</li>
   <li>Preprocess: The images are standardized by resampling, normalizing pixel intensity, and
   cropping.</li>
   <li>Split: The data is divided into training and validation sets using four MRI modalities
   (FLAIR, T1, T1ce, T2).</li>
   <li>nnU-Net auto-config: The nnU-Net framework automatically configures the network
   architecture and planning based on the dataset.</li>
   <li>Train model with augmentation: The AI model is trained using data augmentation
   (rotating/flipping images) to improve learning.</li>
   <li>Validate & select/ensemble: The model is tested for accuracy, and the best version (or a
   combination of models) is selected.</li>
   <li>Inference: The trained AI performs the actual tumor segmentation (prediction) on the .nii
   files.</li>
   <li>Post-process: The output labels are cleaned up to remove noise, and the final segmentation
   is saved as a .nii file.</li>
   <li>Quality check acceptable? (Diamond): If the segmentation is good, proceed to
   visualization (Green line); if bad, go back and retrain (Red line).</li>
   <li>Package processed inside Volume Rendering Tool Kit: The final MRI data is packaged
   into a format compatible with the volumetric rendering tools.</li>
   <li>Transfer to Unity project as a game object: The packaged data is imported into the Unity
   software as a manipulatable 3D object.</li>
   <li>Convert for AR: The object's volume and surface materials are adjusted to look correct in
   an Augmented Reality environment.</li>
   <li>Adding interactable features to the object: Features are added to allow the user to grab,
   move, or rotate the brain model in 3D space.</li>
   <li>Deploy in Unity Engine: The Unity project is prepared and configured for deployment to
   the hardware.</li>
   <li>Builded and Runned inside the Metaquest 3: The application is compiled ("built") and
   <li>launched on the Meta Quest 3 headset.</li>
   <li>End: The process is complete.</li>
</ul>

<h3>4.2 Technology Stack</h3>
<p>Processing Pipeline (Python):</p>
<ul>
  <li>Python 3.9-3.11</li>
  <li>PyTorch 1.12+ (deep learning framework)</li>
  <li>nnU-Net V2 (segmentation framework)</li>
  <li>Pnibabel (NIfTI file I/O)</li>
  <li>scikit-image (computer vision algorithms)</li>
</ul>

<p>VR Application (Unity):</p>
<ul>
  <li>Unity 6000.0 LTS</li>
  <li>C# scripting</li>
  <li>Meta XR Tools</li>
  <li>Meta XR SDK</li>
  <li>Unity Volume Rendering Plugin (mlavik1/UnityVolumeRendering)</li>
</ul>
<p>Hardware:</p>
<ul>
  <li>Processing Workstation: NVIDIA GPU (RTX 5060 or higher recommended), 24GB+ RAM</li>
  <li>VR Headset: Meta Quest 3</li>
</ul>

<hr>

<h2>5. Conclusion</h2>

<h3>5.1 Summary of Methodology</h3>
<p>This methodology report has presented a comprehensive framework for developing a VR-based
brain tumor visualization system that bridges advanced medical imaging processing with
immersive technology. The proposed system integrates two major components: automated tumor
segmentation using state-of-the-art deep learning (Part I) and immersive VR visualization using
Meta Quest 3 (Part II).
Part I establishes a robust processing pipeline that transforms multi-modal MRI data from the
BraTS2020 dataset into high-quality tumor segmentations using nnU-Net architecture. The
segmented tumors are then integrated into a standardized brain template through spatial alignment,
intensity enhancement, and multi-scale boundary blending, creating anatomically plausible
synthetic volumes suitable for visualization.
Part II details the conversion of medical imaging data to VR-compatible formats and the
implementation of an immersive visualization environment in Unity. The system leverages Meta
Quest 3's standalone VR capabilities to provide intuitive, interactive 3D exploration of brain tumor
anatomy without requiring expensive workstations or tethered hardware.
</p>

<h3>5.2 Key Innovations</h3>
<p>
The proposed system introduces several innovative aspects:
</p>
<ol>
  <li>End-to-End Automation: Complete pipeline from raw MRI scans to VR-ready volumes without
manual intervention</li>
  <li>Ultra-Visible Enhancement: Novel intensity modulation scheme (4x contrast) specifically
designed for volume rendering clarity</li>
  <li>Multi-Scale Blending: Biologically-inspired boundary smoothing that mimics realistic tumor
infiltration patterns</li>
  <li>Standalone VR Deployment: First implementation targeting standalone mobile VR (Meta Quest
3) for medical volume visualization</li>
  <li>Immersive Pre-operative Assessment: Designed to facilitate complex neurosurgical decision-
making, the platform allows for precise visualization of deep brain structures, aiding in the
determination of optimal surgical corridors and risk minimization.</li>
  <li>Interactive Training & Communication: The system adapts its high-resolution rendering
capabilities for medical education, providing an intuitive interface for teaching complex
neuroanatomy to trainees and explaining surgical procedures to patients.</li>
</ol>

<h3>5.3 Expected Impact</h3>
<p>The successful implementation of this system is expected to have significant impacts across
multiple domains:
Medical Education: Medical students and residents will gain access to realistic, interactive 3D
tumor cases that can be explored from any angle, providing superior spatial understanding
compared to traditional textbook diagrams or 2D images.
Patient Communication: Patients and their families will benefit from intuitive visualizations that
clearly demonstrate tumor location, size, and relationship to critical brain structures.
Clinical Workflow: Integrated into the neurosurgical planning pipeline, this system delivers rapid
visualization tools that serve as a robust augmentation to traditional imaging modalities.</p>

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

