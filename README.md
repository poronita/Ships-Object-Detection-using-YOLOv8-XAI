<!DOCTYPE html>
<html lang="en">

<body>

<div class="container fade">

<header>
<h1>🚢 Ship Detection using YOLOv8 + Explainable AI 🤖</h1>
<p>Advanced Object Detection with Transparent and Interpretable Deep Learning 🔍</p>
</header>


<div class="section">
<h2>📘 Introduction</h2>

<p>
This repository presents a complete implementation of <b>ship detection from aerial imagery</b> using the state-of-the-art <b>YOLOv8 object detection framework</b> combined with practical <b>Explainable AI (XAI)</b> methodologies.
</p>

<p>
The project not only focuses on achieving accurate detection performance but also emphasizes <b>model transparency, interpretability, and decision understanding</b>—critical aspects for deploying AI systems in real-world maritime and defense applications.
</p>

<p>
The workflow demonstrates how modern deep learning models can be transformed from black-box predictors into interpretable and trustworthy decision-support systems.
</p>
</div>


<div class="section">
<h2>📚 Table of Contents</h2>
<ul>
<li>🚀 Introduction</li>
<li>🎯 Objective</li>
<li>💼 Business Goal</li>
<li>🗄️ Datasets</li>
<li>📊 Analysis & Methodology</li>
<li>⚠ Limitations</li>
<li>✅ Conclusions</li>
<li>🙏 Acknowledgement</li>
<li>🛠️ How to Use This Repository</li>
</ul>
</div>



<div class="section">
<h2>🎯 Objective</h2>

<p>The core objectives of this project are:</p>

<ul>
<li>🔎 Develop an automated system for accurate ship detection from aerial images</li>
<li>🧠 Train and evaluate the YOLOv8 deep learning model on annotated maritime data</li>
<li>🌈 Implement Explainable AI techniques to interpret model predictions</li>
<li>📈 Analyze detection confidence and model behavior</li>
<li>💡 Build an interactive pipeline for end-user visualization and analysis</li>
</ul>
</div>



<div class="section">
<h2>💼 Business Goal</h2>

<p>
Reliable detection of ships and vessels from satellite or aerial imagery has high strategic and commercial value. Potential real-world applications include:
</p>

<ul>
<li>🛡️ Maritime safety and early collision warning systems</li>
<li>🚨 Monitoring of illegal fishing and unauthorized vessels</li>
<li>🌊 Coastal surveillance and border protection</li>
<li>📡 Real-time marine traffic analytics</li>
<li>🧪 Environmental monitoring and pollution control</li>
<li>🚢 Smart port and harbor management</li>
</ul>

<p>
By integrating Explainable AI, this system ensures that decisions made by the AI model can be clearly understood and validated by human operators.
</p>

</div>



<div class="section">
<h2>🗄️ Datasets</h2>

<h3>📑 Data Definition</h3>

<p>
The dataset used in this project consists of high-resolution aerial images with professionally annotated bounding boxes for ship detection. Annotations are provided in the YOLO format, enabling direct integration with modern object detection frameworks.
</p>

<h3>ℹ️ About the Data</h3>

<ul>
<li>🖼️ Approximately <b>26,900 images</b></li>
<li>🏷️ Single target class: <b>Ship</b></li>
<li>📂 Organized split: Training / Validation / Testing</li>
<li>📐 Accurate bounding box annotations</li>
<li>🛰️ Real-world aerial and satellite imagery</li>
</ul>

<p>
<b>Dataset Credit:</b>  
Data has been sourced from Kaggle:  
<a href="https://www.kaggle.com/datasets/siddharthkumarsah/ships-in-aerial-images" target="_blank">
<i class="fa-brands fa-kaggle"></i> Ships in Aerial Images Dataset
</a>
</p>

</div>



<div class="section">
<h2>📊 Analysis & Methodology</h2>

<h3>🛠 Technologies Used</h3>

<span class="badge">🐍 Python</span>
<span class="badge">🔥 YOLOv8</span>
<span class="badge">👁 OpenCV</span>
<span class="badge">📈 Matplotlib</span>
<span class="badge">🤖 Explainable AI</span>
<span class="badge">☁️ Google Colab</span>

<p>
The system is implemented entirely in Python using the Ultralytics YOLOv8 framework for object detection. OpenCV and Matplotlib are used for visualization, while custom occlusion-based techniques are applied for Explainable AI analysis.
</p>


<h3>🧩 Explainable AI (XAI) Approach</h3>

<p>
Traditional deep learning models act as “black boxes.” To overcome this, the following XAI strategies were incorporated:
</p>

<ul>
<li>📦 Bounding-box visualization to explain localized attention</li>
<li>🌡️ Occlusion Sensitivity Heatmaps to identify important regions</li>
<li>📉 Confidence score analytics to study model certainty</li>
<li>🧪 Hard-case mining for error analysis</li>
<li>🔍 Comparative visual explanations for decision validation</li>
</ul>

<p>
These methods allow users to understand <b>why</b> the model predicted a ship in a specific region rather than simply accepting raw predictions.
</p>


<h3>🎯 Practical Use Cases</h3>

<ul>
<li>🚢 Automated harbor and port monitoring</li>
<li>🛰️ Satellite image intelligence systems</li>
<li>🛡️ Maritime defense and surveillance</li>
<li>📚 Research in remote sensing and AI transparency</li>
<li>🧠 Educational demonstrations of XAI concepts</li>
</ul>

</div>



<div class="section">
<h2>⚠ Limitations</h2>

<p>
This implementation serves as a functional proof-of-concept and has the following limitations:
</p>

<ul>
<li>🔬 The model was trained on a <b>relatively small batch and limited epochs</b> due to computational constraints</li>
<li>⚡ Training was conducted on a lightweight configuration for demonstration purposes</li>
<li>📉 Performance can be significantly improved with larger batch sizes, longer training, and hyperparameter tuning</li>
<li>🖥️ Real-time deployment would require further optimization</li>
</ul>

<p>
With access to higher computational resources and extended training, detection accuracy and robustness can be substantially enhanced.
</p>

</div>



<div class="section">
<h2>✅ Conclusions</h2>

<ul>
<li>YOLOv8 proves to be an effective and efficient model for ship detection 🚀</li>
<li>Explainable AI adds transparency and trust to automated systems 🔎</li>
<li>Occlusion-based heatmaps provide meaningful interpretability 🌈</li>
<li>The developed pipeline is modular and extensible 🔁</li>
<li>The approach can be adapted to many other object detection domains 📦</li>
</ul>

<p>
Overall, the project demonstrates how advanced deep learning can be combined with XAI to build reliable and human-understandable AI solutions.
</p>

</div>



<div class="section">
<h2>🙏 Acknowledgement</h2>

<p>
This project would not have been possible without:
</p>

<ul>
<li>💙 Kaggle community for providing the open dataset</li>
<li>🔥 Ultralytics for the YOLOv8 framework</li>
<li>🌍 Open-source developers and researchers in Explainable AI</li>
<li>📘 Online communities that promote transparent AI research</li>
</ul>
</div>



<div class="section">
<h2>🛠️ How to Use This Repository</h2>

<p>Clone the repository:</p>

<pre>
git clone https://github.com/your-username/ship-detection-xai.git
</pre>

<p>Install required dependencies:</p>

<pre>
pip install -r requirements.txt
</pre>

<p>
Open the provided Jupyter Notebook or Google Colab file and execute cells sequentially to:
</p>

<ul>
<li>Train the YOLOv8 model</li>
<li>Run predictions on new images</li>
<li>Generate XAI heatmaps and explanations</li>
<li>Analyze model performance</li>
</ul>

<p>
The system also supports uploading custom images and generating real-time explainability visualizations.
</p>

</div>



<div class="footer">

<p>
Created by <b>@poronita</b> — feel free to connect! 🤝
</p>

<p>
<a href="https://linkedin.com/in/prathvibhatti08" target="_blank" style="color:white">
<i class="fa-brands fa-linkedin"></i> LinkedIn: linkedin.com/in/prathvibhatti08
</a>
</p>

<p>Always open to collaborations, ideas, and opportunities! 🌟</p>

</div>


</div>
</body>
</html>
