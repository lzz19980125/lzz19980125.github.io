---
layout: archive
title: "Selected Projects"
permalink: /projects/
author_profile: true
redirect_from:
  - /resume

---

<hr style="border: 0; border-top: 1px solid rgba(128,128,128, 0.2); margin: 20px 0 40px 0;">

<style>
.project-journal { color:#00756d; font-weight:700; font-size:.82rem; letter-spacing:.08em; text-transform:uppercase; }
html[data-theme="dark"] .project-journal { color:#89e2d3; }
#madde-nda-venue { margin-bottom:6px; }
.project-actions { display:flex; flex-wrap:wrap; gap:10px 15px; margin:0 0 25px; }
.project-actions a, .project-actions a:visited {
  display:inline-block; background:rgba(0,123,255,.1); color:#007bff;
  padding:6px 12px; border:1px solid rgba(0,123,255,.2); border-radius:4px;
  text-decoration:none; font-weight:bold; font-size:.9rem; line-height:1.5; white-space:nowrap;
  transition:background-color .2s, border-color .2s;
}
.project-actions a:hover, .project-actions a:focus-visible { background:rgba(0,123,255,.16); color:#007bff; border-color:rgba(0,123,255,.45); text-decoration:none; }
.project-actions a:focus-visible { outline:2px solid #007bff; outline-offset:3px; }
@media (max-width:440px) {
  .project-actions { gap:6px; }
  .project-actions a, .project-actions a:visited { padding:6px 7px; font-size:.82rem; }
}
</style>

<!-- 项目卡片容器 -->

<div style="display: flex; flex-wrap: wrap; gap: 30px; margin-bottom: 50px; align-items: flex-start;">


  <!-- 左侧：视频区域容器 (垂直排列) -->

  <div style="flex: 1 1 450px; min-width: 300px; display: flex; flex-direction: column; gap: 15px;">


    <!-- 视频 1：3D Vision -->
    <div style="position: relative;">
      <!-- 标签 Badge -->
      <div style="position: absolute; bottom: 12px; left: 12px; background-color: #0056b3; color: white; padding: 4px 10px; font-size: 0.8rem; font-weight: bold; z-index: 5; border-radius: 4px; box-shadow: 0 2px 4px rgba(0,0,0,0.3); letter-spacing: 0.5px;">
        3D Vision
      </div>
      <!-- 视频播放器 -->
      <video width="100%" autoplay loop muted playsinline controls style="border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2); display: block; border: 1px solid rgba(128,128,128, 0.2);">
        <source src="/files/case_1_3D.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>
    
    <!-- 视频 2：3D Flow (新增) -->
    <div style="position: relative;">
      <!-- 标签 Badge -->
      <div style="position: absolute; bottom: 12px; left: 12px; background-color: #0056b3; color: white; padding: 4px 10px; font-size: 0.8rem; font-weight: bold; z-index: 5; border-radius: 4px; box-shadow: 0 2px 4px rgba(0,0,0,0.3); letter-spacing: 0.5px;">
        3D Vision
      </div>
      <!-- 视频播放器 -->
      <video width="100%" autoplay loop muted playsinline controls style="border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2); display: block; border: 1px solid rgba(128,128,128, 0.2);">
        <source src="/files/case_2_3D.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>
    
    <!-- 视频 3：3D Flow (新增) -->
    <div style="position: relative;">
      <!-- 标签 Badge -->
      <div style="position: absolute; bottom: 12px; left: 12px; background-color: #0056b3; color: white; padding: 4px 10px; font-size: 0.8rem; font-weight: bold; z-index: 5; border-radius: 4px; box-shadow: 0 2px 4px rgba(0,0,0,0.3); letter-spacing: 0.5px;">
        3D Vision
      </div>
      <!-- 视频播放器 -->
      <video width="100%" autoplay loop muted playsinline controls style="border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2); display: block; border: 1px solid rgba(128,128,128, 0.2);">
        <source src="/files/case_5_3D.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>

  </div>

<!-- 右侧：文字区域 -->

  <div style="flex: 1 1 400px; min-width: 300px; padding-left: 10px;">


    <!-- 标题 -->
    <div id="madde-nda-venue" class="project-journal">Ocean Engineering &nbsp;·&nbsp; 2026</div>
    <h3 style="margin-top: 0; margin-bottom: 15px; font-size: 1.4rem; line-height: 1.3; font-weight: 800;">
      MadDE-NDA: Collision-Free Time-Optimal Planning of Underwater Gliders in Time-Varying Currents via Adaptive <strong>N</strong>iching <strong>D</strong>ual-<strong>A</strong>rchive Differential Evolution
    </h3>

<!-- 按钮容器：使用 display: flex 让内部元素水平排列，gap 控制间距 -->

    <div class="project-actions" role="group" aria-label="MadDE-NDA links">
      <a href="https://rapid-route.github.io/" hreflang="en">[English Website]</a>
      <a href="https://rapid-route.github.io/index_cn.html" lang="zh-CN" hreflang="zh-CN">[中文网站]</a>
      <a href="https://doi.org/10.1016/j.oceaneng.2026.127215">[Paper]</a>
    </div>
    
    <!-- 详细摘要 (扩充版) -->
    <div style="font-size: 0.95rem; line-height: 1.6; opacity: 0.9; text-align: justify; margin-bottom: 20px;">
      <p style="margin-bottom: 15px;">
        We propose a highly efficient <strong>GPU-accelerated 4D path planning framework</strong> for Autonomous Underwater Gliders (AUGs) operating in complex, time-varying ocean currents. To overcome the curse of dimensionality inherent in long-range missions, we introduce a fixed-dimensional <strong>B-spline trajectory encoding</strong>. Dynamic feasibility is strictly verified through <strong>RK4 integration</strong>, while continuous-domain collision safety over complex seabed topography is guaranteed using an <strong>ESDF-based Sphere Tracing</strong> strategy, eliminating the tunneling effect seen in traditional discrete sampling.
      </p>
      <p style="margin-bottom: 0;">
        To tackle the highly multimodal search landscape induced by ocean currents and terrain, we develop a novel optimizer named <strong>MadDE-NDA</strong> (Niching Dual-Archive). It features dual cooperative archives to balance quality retention and diversity preservation, coupled with a stagnation-triggered niching mechanism. Accelerated by massive GPU parallelism for population-level evaluation, the framework demonstrates superior safety, efficiency, and robustness in realistic simulations utilizing high-resolution <strong>GEBCO</strong> bathymetry and <strong>CMEMS</strong> spatiotemporal ocean currents.
      </p>
    </div>

</div>
<!-- 项目结束 -->

<hr style="border: 0; border-top: 1px solid rgba(128,128,128, 0.2); margin: 40px 0;">


</div>
<!-- 项目结束 -->

<hr style="border: 0; border-top: 1px solid rgba(128,128,128, 0.2); margin: 40px 0;">


<!-- CargoForge3D Project -->

<div style="display: flex; flex-wrap: wrap; gap: 30px; margin-bottom: 50px; align-items: flex-start;">


  <!-- Left: project figures -->

  <div style="flex: 1 1 450px; min-width: 300px; display: flex; flex-direction: column; gap: 15px;">
    <div style="position: relative;">
      <img src="https://lzz19980125.github.io/images/cargo-forge3d-algorithm-overview.png" alt="CargoForge3D algorithm overview" style="width: 100%; border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2); display: block; border: 1px solid rgba(128,128,128, 0.2);">
    </div>

    <div style="position: relative;">
    
      <img src="https://lzz19980125.github.io/images/cargo-forge3d-system-architecture.png" alt="CargoForge3D system architecture" style="width: 100%; border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2); display: block; border: 1px solid rgba(128,128,128, 0.2);">
    </div>
    <div style="position: relative;">
      <div style="position: absolute; bottom: 12px; left: 12px; background-color: #0056b3; color: white; padding: 4px 10px; font-size: 0.8rem; font-weight: bold; z-index: 5; border-radius: 4px; box-shadow: 0 2px 4px rgba(0,0,0,0.3); letter-spacing: 0.5px;">
        Demo Video
      </div>
      <video width="100%" autoplay loop muted playsinline controls style="border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2); display: block; border: 1px solid rgba(128,128,128, 0.2);">
        <source src="/files/cargo-forge3d.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>

  </div>

  <!-- Right: project description -->

  <div style="flex: 1 1 400px; min-width: 300px; padding-left: 10px;">
    <h3 style="margin-top: 0; margin-bottom: 15px; font-size: 1.4rem; line-height: 1.3; font-weight: 800;">
      CargoForge3D: Multi-GPU Generative 3D Reconstruction Service for Port Breakbulk Cargo Digital Twin Assets
    </h3>


    <div class="project-actions" role="group" aria-label="CargoForge3D links">
      <a href="https://lzz19980125.github.io/cargo-forge3d/" hreflang="en">[English Website]</a>
      <a href="https://lzz19980125.github.io/cargo-forge3d/zh.html" lang="zh-CN" hreflang="zh-CN">[中文网站]</a>
    </div>
    
    <div style="font-size: 0.95rem; line-height: 1.6; opacity: 0.9; text-align: justify; margin-bottom: 20px;">
      <p style="margin-bottom: 15px;">
        In collaboration with the <strong>Shandong Port Yantai Port Science and Innovation Center</strong>, this project targets rapid mesh asset generation, MB-level model archiving, non-contact cargo acquisition, and real-scale restoration for port breakbulk cargo digital twins. Based on <strong>Tencent Hunyuan3D-2.1</strong>, the system builds an integrated workflow covering image acquisition, generative 3D reconstruction, scale calibration, and digital-twin-ready asset export.
      </p>
      <p style="margin-bottom: 15px;">
        For fast white-mesh generation after crane-triggered image capture, I integrated <strong>HiCache++</strong> into the Shape DiT sampling loop by reusing historical velocity fields and skipping selected DiT forward passes. On an NVIDIA RTX 4080, the 30-step shape sampling time was reduced from <strong>40 s to 7 s</strong>, and the shape end-to-end latency decreased from <strong>67.3 s to 24.0 s</strong>, achieving about <strong>2.8x acceleration</strong> while preserving the downstream mesh pipeline.
      </p>
      <p style="margin-bottom: 15px;">
        To address the 16GB VRAM limit of a single RTX 4080, I designed a <strong>FastAPI + Redis + PostgreSQL</strong> asynchronous serving system with separate shape and texture queues. GPU0 runs a resident white-mesh worker, while GPU1 runs a resident PBR texture worker. The service supports priority scheduling, backpressure, retry/recovery, job auditing, artifact tracking, and resource monitoring. The measured Shape/Texture P95 latencies are <strong>45.4 s / 321.3 s</strong>, corresponding to about <strong>269 textured GLB assets per day</strong> on one dual-4080 node.
      </p>
      <p style="margin-bottom: 0;">
        To improve Hunyuan3D-2.1 on irregular port cargo, I used Hunyuan3D-3.1 as a teacher model to construct <strong>100 real yard-image / high-quality GLB pseudo-label pairs</strong>. After mesh cleaning, watertight conversion, SDF sampling, and multi-view conditional rendering, a <strong>Rank-16 LoRA</strong> domain adaptation was trained for cargo geometry. On the validation set, Chamfer-L1 decreased from <strong>0.0511 to 0.0327</strong> and F-score@0.05 improved from <strong>0.670 to 0.793</strong>.
      </p>
    </div>

  </div>

</div>
<!-- CargoForge3D Project End -->

<hr style="border: 0; border-top: 1px solid rgba(128,128,128, 0.2); margin: 40px 0;">

<!-- JT3D Project -->
<style>
#jt3d-project { display:flex; flex-wrap:wrap; align-items:center; gap:30px; margin:0 0 44px; scroll-margin-top:6rem; }
#jt3d-project .jt-art { flex:1 1 410px; min-width:0; }
#jt3d-project .jt-art a { border:0; background:none; text-decoration:none; }
#jt3d-project .jt-text { flex:1 1 425px; min-width:0; }
#jt3d-project img { display:block; box-sizing:border-box; width:100%; height:auto; margin:0; border:1px solid rgba(128,128,128,.2); border-radius:8px; box-shadow:0 5px 15px rgba(21,45,84,.12); }
#jt3d-project h3 { margin:6px 0 14px; font-size:1.4rem; line-height:1.3; font-weight:800; letter-spacing:-.014em; }
#jt3d-project .jt-framework { display:block; cursor:zoom-in; }
#jt3d-project .jt-framework img { padding:8px; background:#fff; }
#jt3d-project p { margin:0 0 13px; font-size:.95rem; line-height:1.6; }
#jt3d-project p:last-child { margin-bottom:0; }
#jt3d-project .jt-caption { font-size:.82rem; line-height:1.55; opacity:.91; margin-top:12px; }
@media (max-width:880px) {
  #jt3d-project { gap:20px; scroll-margin-top:9rem; }
  #jt3d-project .jt-art, #jt3d-project .jt-text { flex-basis:100%; }
  #jt3d-project .jt-art { max-width:600px; margin-inline:auto; }
  #jt3d-project h3 { font-size:1.27rem; }
}
</style>

<div id="jt3d-project" role="region" aria-labelledby="jt3d-heading">
  <div class="jt-art">
    <a href="https://lzz19980125.github.io/JT3D/#demo" style="display:block;" aria-label="JT3D joint segmentation example">
      <img width="840" height="698" src="/images/jt3d-overview.svg" alt="Three shared change points in a synthetic tensor and the instance-specific correlation matrices for segment 2">
    </a>
    <p class="jt-caption"><strong>Joint segmentation of a synthetic tensor.</strong> In the second segment [73, 156), the correlation between the first two variables is 0.96 in A, 0.95 in B and −0.84 in C.</p>
    <a class="jt-framework" href="/images/jt3d-framework.png" aria-label="View the full-resolution JT3D framework diagram" title="JT3D framework · View full resolution">
      <img loading="lazy" decoding="async" width="2800" height="1227" src="/images/jt3d-framework.png" alt="JT3D framework. Joint segmentation estimates shared change points across instances. Interpretable analysis compares segment means and correlation matrices.">
    </a>
  </div>
  <div class="jt-text">
    <div class="jt-venue project-journal">Neurocomputing &nbsp;·&nbsp; 2026</div>
    <h3 id="jt3d-heading">JT3D: Joint Temporal Segmentation for Common Pattern Discovery in 3D Tensor Time Series via Segmented Gaussian Modeling and Information-Gain</h3>
    <div class="project-actions jt-actions" role="group" aria-label="JT3D links">
      <a href="https://lzz19980125.github.io/JT3D/" hreflang="en">[English Website]</a>
      <a href="https://lzz19980125.github.io/JT3D/zh.html" lang="zh-CN" hreflang="zh-CN">[中文网站]</a>
      <a href="https://doi.org/10.1016/j.neucom.2026.133453">[Paper]</a>
    </div>
    <p><strong>JT3D</strong> identifies shared change points in third-order tensor time series. A segmented Gaussian model assigns a common temporal partition to all instances and estimates a separate mean vector and covariance matrix for each instance within each segment.</p>
    <p>JT3D combines <strong>greedy search and local refinement</strong> to estimate change-point locations. An <strong>information gain criterion</strong> determines the number of change points. The resulting partition permits direct comparisons of mean vectors and correlation matrices across instances.</p>
    <p>The evaluation covers 22 real-world datasets. Across 14 CMU MoCap sequences, JT3D achieved the highest mean tolerance-based F1 score (<strong>0.9484</strong>) and the lowest mean normalized MAE (<strong>0.00991</strong>) among eight methods.</p>
  </div>
</div>
<!-- JT3D Project End -->

<hr style="border: 0; border-top: 1px solid rgba(128,128,128, 0.2); margin: 40px 0;">

