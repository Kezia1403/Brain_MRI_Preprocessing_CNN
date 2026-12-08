<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Brain MRI Preprocessing README</title>
<meta name="claude:search" content="GitHub-style README page for a Brain MRI preprocessing and CNN feature extraction project using ResNet50, PCA, t-SNE and cosine similarity. Sections cover about, objectives, libraries, workflow, key concepts, results, repository structure, how to run, learning outcomes, future scope and conclusion. Looks like a rendered GitHub repository README with emoji headings.">
<style>
:root{--bg:#ffffff;--fg:#1f2328;--muted:#59636e;--line:#d1d9e0;--soft:#f6f8fa;--link:#0969da;--btn:#0969da;--btnfg:#fff;
--sans:-apple-system,BlinkMacSystemFont,"Segoe UI","Noto Sans",Helvetica,Arial,sans-serif;--mono:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d1117;--fg:#e6edf3;--muted:#9198a1;--line:#30363d;--soft:#161b22;--link:#4493f8;--btn:#1f6feb;--btnfg:#fff}}
:root[data-theme="dark"]{--bg:#0d1117;--fg:#e6edf3;--muted:#9198a1;--line:#30363d;--soft:#161b22;--link:#4493f8;--btn:#1f6feb;--btnfg:#fff}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.6 var(--sans)}
.page{max-width:900px;margin:0 auto;padding:24px 20px 60px}
.bar{display:flex;align-items:center;justify-content:space-between;border:1px solid var(--line);border-bottom:0;border-radius:8px 8px 0 0;background:var(--soft);padding:10px 16px;font-size:14px;font-weight:600}
.bar button{font:inherit;font-weight:400;font-size:13px;color:var(--muted);background:none;border:1px solid var(--line);border-radius:6px;padding:3px 10px;cursor:pointer}
.md{border:1px solid var(--line);border-radius:0 0 8px 8px;padding:32px 36px}
@media(max-width:600px){.md{padding:20px 16px}}
h1,h2,h3{line-height:1.25;font-weight:600}
h1{font-size:2em;text-align:center;margin:0 0 8px;padding-bottom:.3em;border-bottom:1px solid var(--line)}
h2{font-size:1.5em;margin:28px 0 14px;padding-bottom:.3em;border-bottom:1px solid var(--line)}
.sub{text-align:center;font-size:1.15em;font-weight:600;margin:12px 0 14px}
.chips{display:flex;flex-wrap:wrap;gap:6px;justify-content:center;margin-bottom:16px}
.chip{display:inline-flex;font:600 11px/1 var(--mono);border-radius:4px;overflow:hidden;text-transform:uppercase;letter-spacing:.06em}
.chip span{padding:6px 9px;color:#fff}.chip span:first-child{background:#555}
.c1 span:last-child{background:#0e75b6}.c2 span:last-child{background:#2e8b57}.c3 span:last-child{background:#c0392b}.c4 span:last-child{background:#6f42c1}
.cta{text-align:center;margin:0 0 18px}
.cta a{display:inline-block;background:var(--btn);color:var(--btnfg);text-decoration:none;font-weight:600;font-size:14px;padding:7px 16px;border-radius:6px}
p{margin:0 0 16px}a{color:var(--link)}
ul,ol{padding-left:2em;margin:0 0 16px}li{margin:4px 0}
hr{border:0;border-top:1px solid var(--line);margin:20px 0}
code{font:85% var(--mono);background:var(--soft);padding:.2em .4em;border-radius:6px}
pre{background:var(--soft);border-radius:6px;padding:16px;overflow:auto;font:85%/1.45 var(--mono);margin:0 0 16px}
pre code{background:none;padding:0;font-size:100%}
.tw{overflow-x:auto;margin:0 0 16px}
table{border-collapse:collapse;min-width:100%;font-size:14px}
th,td{border:1px solid var(--line);padding:6px 13px}
th{font-weight:600}tr:nth-child(2n) td{background:var(--soft)}
.author{text-align:center;margin-top:30px}
</style>
</head>
<body>
<div class="page">
<div class="bar"><span>README</span><button id="t" type="button">Switch theme</button></div>
<article class="md">
<h1>🧠 Brain MRI Preprocessing &amp; CNN-Based Feature Extraction</h1>
<div class="sub">Medical Image Processing | Deep Learning | ResNet50 | Feature Analysis</div>
<div class="chips">
<span class="chip c1"><span>Python</span><span>3</span></span>
<span class="chip c3"><span>TensorFlow</span><span>Keras</span></span>
<span class="chip c2"><span>CNN</span><span>ResNet50</span></span>
<span class="chip c4"><span>Google Colab</span><span>Notebook</span></span>
</div>
<p style="text-align:center">A comprehensive implementation of Brain MRI visualization, preprocessing, normalization, CNN-based feature extraction, and feature analysis.</p>
<hr>
<h2>📌 About the Project</h2>
<p>This project focuses on preprocessing and analyzing Brain MRI images using Python, medical imaging libraries, and deep learning techniques. It demonstrates a complete workflow, starting from MRI data loading and visualization to image preprocessing, normalization, and deep learning-based feature extraction.</p>
<p>A pretrained ResNet50 model is used to extract meaningful features from MRI slices. The extracted features are further explored using dimensionality reduction and similarity analysis techniques such as PCA, t-SNE, and Cosine Similarity.</p>
<h2>🎯 Objectives</h2>
<ul>
<li>Load and visualize brain MRI volumes using medical imaging tools.</li>
<li>Visualize MRI images in axial, coronal, and sagittal planes.</li>
<li>Perform denoising, brain masking, cropping, and resizing.</li>
<li>Apply and compare Min-Max, Z-score, and Percentile normalization.</li>
<li>Extract deep learning features using pretrained ResNet50.</li>
<li>Visualize CNN feature maps and analyze extracted features.</li>
<li>Apply PCA and t-SNE for dimensionality reduction.</li>
<li>Analyze feature similarity using Cosine Similarity.</li>
<li>Save extracted features in NumPy and CSV formats.</li>
</ul>
<h2>🛠️ Technologies &amp; Libraries Used</h2>
<ul>
<li><strong>Programming Language:</strong> Python</li>
<li><strong>Numerical Computing:</strong> NumPy, Pandas</li>
<li><strong>Visualization:</strong> Matplotlib</li>
<li><strong>Medical Imaging:</strong> NiBabel, Nilearn</li>
<li><strong>Image Processing:</strong> OpenCV, SciPy</li>
<li><strong>Deep Learning:</strong> TensorFlow / Keras</li>
<li><strong>CNN Architecture:</strong> ResNet50 (Pretrained Model)</li>
<li><strong>Feature Analysis:</strong> Scikit-learn</li>
<li><strong>Environment:</strong> Google Colab / Jupyter Notebook</li>
</ul>
<h2>⚙️ Project Workflow</h2>
<ol>
<li><strong>Data Loading:</strong> Load a brain MRI volume using the MNI152 template or optionally upload custom MRI images in NIfTI, JPG, or PNG format.</li>
<li><strong>MRI Visualization:</strong> Display axial, coronal, and sagittal views, slice montages, and intensity histograms.</li>
<li><strong>Image Preprocessing:</strong> Apply intensity clipping, Gaussian denoising, brain masking (skull-stripping approximation), cropping, and resizing to 224×224.</li>
<li><strong>Image Normalization:</strong> Apply and compare Min-Max, Z-score, and Percentile normalization techniques.</li>
<li><strong>CNN Feature Extraction:</strong> Use pretrained ResNet50 to extract a 2048-dimensional feature vector per MRI slice.</li>
<li><strong>Feature Visualization:</strong> Visualize CNN feature maps to understand the learned image representations.</li>
<li><strong>Feature Analysis:</strong> Apply PCA, t-SNE, and Cosine Similarity to explore relationships and patterns among extracted features.</li>
<li><strong>Saving Results:</strong> Export extracted features in NumPy (.npy) and CSV (.csv) formats for further analysis.</li>
</ol>
<h2>🧠 Key Concepts</h2>
<ul>
<li><strong>MRI:</strong> Magnetic Resonance Imaging used to visualize internal brain structures.</li>
<li><strong>Gaussian Denoising:</strong> Reduces unwanted noise in MRI images.</li>
<li><strong>Brain Masking:</strong> Helps isolate the brain region from surrounding areas.</li>
<li><strong>Normalization:</strong> Standardizes image intensity values.</li>
<li><strong>ResNet50:</strong> A 50-layer residual convolutional neural network used for deep feature extraction.</li>
<li><strong>Feature Maps:</strong> Representations generated by CNN layers that capture image patterns.</li>
<li><strong>PCA:</strong> Reduces feature dimensions while retaining important variance.</li>
<li><strong>t-SNE:</strong> Visualizes high-dimensional feature relationships in lower dimensions.</li>
<li><strong>Cosine Similarity:</strong> Measures similarity between feature vectors.</li>
</ul>
<h2>📊 Results</h2>
<ul>
<li>Brain MRI images were visualized in axial, coronal, and sagittal planes.</li>
<li>Preprocessing generated consistent 224×224 image inputs.</li>
<li>Three normalization techniques were implemented and compared.</li>
<li>Pretrained ResNet50 generated 2048-dimensional feature vectors per slice.</li>
<li>CNN feature maps were visualized to explore learned image representations.</li>
<li>PCA and t-SNE were used to explore the extracted feature space.</li>
<li>Cosine Similarity was used to examine relationships between MRI slice features.</li>
<li>Extracted features were saved in .npy and .csv formats.</li>
</ul>
<h2>📂 Repository Structure</h2>
<pre><code>Brain_MRI_Preprocessing_CNN_Features/
│
├── Brain_MRI_Preprocessing_CNN_Features.ipynb
├── outputs/
│   ├── extracted_features.npy
│   └── extracted_features.csv
│
├── requirements.txt
├── README.md
└── LICENSE
</code></pre>
<h2>🚀 How to Run the Project</h2>
<ol>
<li>Clone or download this repository.</li>
<li>Open the notebook in Google Colab or Jupyter Notebook.</li>
<li>Run the notebook cells sequentially.</li>
<li>The default workflow automatically downloads the MNI152 brain template.</li>
<li>For custom MRI images, enable the <code>USE_UPLOAD</code> option and provide your images.</li>
<li>Execute preprocessing, normalization, and ResNet50 feature extraction.</li>
<li>Explore the feature visualizations and analysis plots.</li>
<li>Access the exported feature files for further analysis.</li>
</ol>
<h2>📚 Learning Outcomes</h2>
<ul>
<li>Understanding medical imaging data and MRI visualization.</li>
<li>Practical implementation of image preprocessing techniques.</li>
<li>Understanding different image normalization methods.</li>
<li>Learning CNN-based deep feature extraction using ResNet50.</li>
<li>Exploring dimensionality reduction using PCA and t-SNE.</li>
<li>Understanding feature similarity and representation learning.</li>
<li>Working with medical imaging libraries and deep learning frameworks.</li>
</ul>
<h2>🔮 Future Scope</h2>
<ul>
<li>Implement brain tumor classification using CNN architectures.</li>
<li>Experiment with different pretrained deep learning models.</li>
<li>Develop automated MRI-based classification systems.</li>
<li>Explore multimodal medical image analysis.</li>
<li>Evaluate classification models using appropriate performance metrics.</li>
</ul>
<h2>📝 Conclusion</h2>
<p>This project demonstrates how medical image preprocessing and deep learning can be combined to analyze Brain MRI images. Image denoising, brain masking, cropping, and normalization help prepare consistent MRI inputs, while pretrained ResNet50 extracts meaningful 2048-dimensional feature representations from individual slices.</p>
<p>PCA, t-SNE, and Cosine Similarity provide additional insights into the relationships between extracted features. Overall, this project builds a foundation for further applications in medical image analysis, classification, and AI-assisted healthcare research.</p>
<h2>👩‍💻 Author</h2>
<p><strong>Kezia Sara Kuriakose</strong>
Data Science Student | Aspiring Data Analyst</p>
<p>Interested in Data Science, Machine Learning, Deep Learning, and AI-powered healthcare solutions.</p>
<p>⭐ If you find this project useful, consider giving this repository a star!</p>
</article>
</div>
<script>
(function(){var b=document.getElementById('t'),r=document.documentElement;
b.addEventListener('click',function(){var d=r.getAttribute('data-theme')==='dark'||(!r.hasAttribute('data-theme')&&matchMedia('(prefers-color-scheme: dark)').matches);r.setAttribute('data-theme',d?'light':'dark')})})();
</script>
</body>
</html>
