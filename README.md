<!DOCTYPE html>
<html>
<head>
<title>Ship Detection & Explainable AI using YOLOv8</title>

<!-- Icons -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>
body {
    font-family: 'Segoe UI', Arial;
    margin: 0;
    padding: 0;
    background-color: #f4f6f8;
}

.container {
    width: 85%;
    margin: auto;
    padding: 20px;
}

header {
    background: linear-gradient(to right, #0f2027, #203a43, #2c5364);
    color: white;
    padding: 20px;
    text-align: center;
    border-radius: 10px;
}

h1, h2, h3 {
    color: #203a43;
}

.section {
    background: white;
    padding: 20px;
    margin-top: 15px;
    border-radius: 10px;
    box-shadow: 0px 0px 10px #ccc;
    transition: transform 0.2s;
}

.section:hover {
    transform: scale(1.01);
}

ul {
    list-style: none;
}

li {
    padding: 5px;
}

.footer {
    text-align: center;
    padding: 20px;
    margin-top: 20px;
    background: #203a43;
    color: white;
    border-radius: 10px;
}

a {
    text-decoration: none;
    color: #1a73e8;
}

.code {
    background: #1e1e1e;
    color: #00ff00;
    padding: 10px;
    border-radius: 8px;
    font-family: Consolas;
}

.badge {
    background: #2c5364;
    color: white;
    padding: 6px 10px;
    border-radius: 8px;
    margin-right: 5px;
}

</style>
</head>

<body>

<div class="container">

<header>
<h1><i class="fa-solid fa-ship"></i> Ship Detection using YOLOv8 with Explainable AI</h1>
<p>Object Detection & Interpretability for Maritime Applications</p>
</header>

<div class="section">
<h2><i class="fa fa-info-circle"></i> Introduction</h2>

<p>
This repository demonstrates an end-to-end pipeline for detecting ships in aerial images using the state-of-the-art YOLOv8 object detection model.
In addition to accurate detection, the project integrates Explainable AI (XAI) techniques to help understand how and why the model makes predictions.
</p>

<p>
The project is designed for researchers, students, and professionals interested in computer vision applications in maritime safety, surveillance, and remote sensing.
</p>
</div>


<div class="section">
<h2><i class="fa fa-list"></i> Table of Contents</h2>
<ul>
<li>Introduction</li>
<li>Objective</li>
<li>Business Goal</li>
<li>Datasets</li>
<li>Analysis</li>
<li>Conclusions</li>
<li>Acknowledgement</li>
<li>How to Use This Repository</li>
</ul>
</div>


<div class="section">
<h2><i class="fa fa-bullseye"></i> Objective</h2>

<p>
The primary objective of this project is to:
</p>

<ul>
<li>Detect ships accurately from aerial images</li>
<li>Train a YOLOv8 model on real-world maritime data</li>
<li>Interpret predictions using Explainable AI techniques</li>
<li>Build an interactive workflow for visualization</li>
</ul>
</div>


<div class="section">
<h2><i class="fa fa-briefcase"></i> Business Goal</h2>

<p>
Ship detection has multiple real-world applications:
</p>

<ul>
<li>Maritime safety and collision avoidance</li>
<li>Illegal fishing detection</li>
<li>Border and coastal surveillance</li>
<li>Marine traffic monitoring</li>
<li>Defense and security intelligence</li>
</ul>

<p>
By adding Explainable AI on top of object detection, the system becomes more transparent, trustworthy, and decision-ready for real operational use.
</p>

</div>



<div class="section">
<h2><i class="fa fa-database"></i> Datasets</h2>

<h3>Data Definition</h3>

<p>
The dataset used in this project contains aerial images annotated specifically for ship detection.
All annotations are provided in YOLO format with precise bounding boxes around vessels.
</p>

<h3>About the Data</h3>

<ul>
<li>Total Images: ~26,900</li>
<li>Annotation Type: YOLO Bounding Boxes</li>
<li>Single Class: <b>Ship</b></li>
<li>Split: Train / Validation / Test</li>
<li>Image Source: Satellite & Aerial Imagery</li>
</ul>

<p>
<b>Data Credit:</b>  
Dataset has been taken from Kaggle:  
<a href="https://www.kaggle.com/datasets/siddharthkumarsah/ships-in-aerial-images" target="_blank">
Ships in Aerial Images Dataset
</a>
</p>

</div>



<div class="section">
<h2><i class="fa fa-chart-line"></i> Analysis</h2>

<h3>Technologies Used</h3>

<span class="badge">Python</span>
<span class="badge">YOLOv8</span>
<span class="badge">OpenCV</span>
<span class="badge">Matplotlib</span>
<span class="badge">Explainable AI</span>
<span class="badge">Google Colab</span>

<ul>
<li>Deep Learning with YOLOv8</li>
<li>Image Processing using OpenCV</li>
<li>Visualization with Matplotlib & Seaborn</li>
<li>Interactive UI in Google Colab</li>
</ul>


<h3>Explainable AI (XAI) Explained</h3>

<p>
To make the detection process interpretable, the following XAI methods were implemented:
</p>

<ul>
<li>Detection-based visual explanations</li>
<li>Occlusion Sensitivity Maps</li>
<li>Confidence distribution analysis</li>
<li>Heatmap overlays on detected objects</li>
</ul>

<p>
These methods help users understand which parts of an image influenced YOLO predictions the most.
</p>


<h3>Use Cases</h3>

<ul>
<li>Automated harbor monitoring</li>
<li>Illegal ship activity detection</li>
<li>Real-time maritime analytics</li>
<li>Remote sensing research</li>
<li>AI transparency demonstrations</li>
</ul>

</div>



<div class="section">
<h2><i class="fa fa-check-circle"></i> Conclusions</h2>

<p>
The project successfully demonstrates that:
</p>

<ul>
<li>YOLOv8 provides highly accurate ship detection</li>
<li>Explainable AI improves trust in AI systems</li>
<li>Occlusion-based heatmaps are effective for interpretability</li>
<li>The pipeline can be easily extended to other object detection tasks</li>
</ul>

<p>
This approach bridges the gap between black-box AI models and transparent decision-making systems.
</p>
</div>



<div class="section">
<h2><i class="fa fa-hands-helping"></i> Acknowledgement</h2>

<p>
Special thanks to:
</p>

<ul>
<li>Kaggle for providing the dataset</li>
<li>Ultralytics for YOLOv8 framework</li>
<li>Open-source community for amazing tools</li>
<li>All researchers working in Explainable AI</li>
</ul>
</div>



<div class="section">
<h2><i class="fa fa-code"></i> How to Use This Repository</h2>

<p>Clone the repository:</p>

<div class="code">
git clone https://github.com/your-username/ship-detection-xai.git
</div>

<p>Install requirements and run the notebook:</p>

<div class="code">
pip install -r requirements.txt
</div>

<p>Open the Jupyter Notebook or Colab file and execute cells sequentially to train, test, and visualize XAI outputs.</p>

</div>



<div class="footer">
<p>
Created by <b>@poronita</b> — feel free to connect! <br><br>

<a href="https://linkedin.com/in/prathvibhatti08" target="_blank" style="color:white">
<i class="fa-brands fa-linkedin"></i> LinkedIn: linkedin.com/in/prathvibhatti08
</a>

<br><br>
Always open to collaborations, ideas, and opportunities!
</p>
</div>


</div>
</body>
</html>
