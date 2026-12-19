---
layout: home
---

<div class="hero">
  <div class="hero-status">
    <span class="status-indicator"></span>
    <span>Senior Engineer at Bosch · Applied Computer Vision</span>
  </div>

  <h1>Hi, I'm Raunav <span class="wave">👋</span></h1>

  <p class="lead">Computer Vision & ML Engineer — Representation Learning, Signal Processing, First-Principles ML</p>

  <p>I'm a computer vision and machine learning engineer focused on <strong>representation learning</strong>, <strong>signal processing</strong>, and <strong>first-principles machine learning</strong>. Currently working on driver behavior modeling from trajectories and video perception at scale. I use AI-assisted development tools (GitHub Copilot, Claude Code) in my day-to-day engineering work.</p>

  <div class="social-pills">
    <a class="social-pill" href="https://github.com/imraunav" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
      <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path></svg>
      <span>GitHub</span>
    </a>
    <a class="social-pill" href="https://linkedin.com/in/raunav" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">
      <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"></path><rect x="2" y="9" width="4" height="12"></rect><circle cx="4" cy="4" r="2"></circle></svg>
      <span>LinkedIn</span>
    </a>
    <a class="social-pill" href="mailto:raunavghosh@gmail.com" aria-label="Email">
      <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
      <span>Email</span>
    </a>
  </div>
</div>

<h2 class="section-heading">
  <span class="section-icon" aria-hidden="true">
    <svg viewBox="0 0 24 24"><rect x="2" y="7" width="20" height="14" rx="2" ry="2"></rect><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"></path></svg>
  </span>
  <span>Experience</span>
</h2>

<div class="entry-row">
  <a class="entry-logo-link" href="https://www.linkedin.com/company/bosch-global-software-technologies/" target="_blank" rel="noopener noreferrer" title="Bosch Global Software Technologies on LinkedIn" aria-label="Bosch Global Software Technologies">
    <img src="/assets/images/logos/bosch.svg" alt="Bosch Global Software Technologies" class="entry-logo" />
  </a>
  <div class="entry-content">
    <div class="item-header">
      <h3>Senior Engineer — <a href="https://www.linkedin.com/company/bosch-global-software-technologies/" target="_blank" rel="noopener noreferrer" class="org-link">Bosch Global Software Technologies</a></h3>
      <span class="date-badge">December 2025 – Present</span>
    </div>
  </div>
</div>

<ul class="experience-list">
  <li><strong>Self-Supervised Trajectory Representation:</strong> Designed self-supervised learning backbones leveraging DINO-style self-distillation and contrastive objectives to model joint ego- and surrounding-agent spatio-temporal dynamics.</li>
  <li><strong>Transformer-Based Kinematic Architecture:</strong> Implemented a pure Transformer backbone with Rotary Position Embeddings (RoPE) to encode multi-agent kinematic and positional state sequences across discrete timesteps into compact scenario embeddings.</li>
  <li><strong>Large-Scale Scenario Mining & Retrieval:</strong> Built embedding-based retrieval pipelines to query across ~10,000 hours of unlabelled driving logs, reaching ~70% Recall@30 on rare safety-critical maneuvers (e.g., cut-ins, lane changes, and unprotected left/right turns).</li>
  <li><strong>Map-Based Scenario Tagging:</strong> Developed algorithms fusing OpenStreetMap road geometry with GPS track time series to automatically tag driving scenarios (highway ramps, intersections, left/right turns at intersections, intersection and non-intersection U-turns) at ≥90% precision.</li>
  <li><strong>Automated Curation for Downstream AI:</strong> Structured embedding spaces used for vector search to curate targeted corner-case datasets, feeding downstream behavioral prediction and Vision-Language-Action (VLA) modeling pipelines.</li>
  <li><strong>JEPA-Based Driving Policy (In Progress):</strong> Fine-tuning a Drive-JEPA-style driving model with an 80M-parameter V-JEPA 2.1 ViT backbone, approaching the published results on the NAVSIM v2 benchmark.</li>
  <li><strong>Multimodal Perception (In Progress):</strong> Developing video-based representation learning to enable cross-modal retrieval aligning temporal trajectories with visual scene dynamics.</li>
</ul>

<div class="entry-row">
  <a class="entry-logo-link" href="https://www.linkedin.com/company/vehant/" target="_blank" rel="noopener noreferrer" title="Vehant Technologies on LinkedIn" aria-label="Vehant Technologies">
    <img src="/assets/images/logos/vehant.webp" alt="Vehant Technologies" class="entry-logo" />
  </a>
  <div class="entry-content">
    <div class="item-header">
      <h3>Computer Vision Engineer — <a href="https://www.linkedin.com/company/vehant/" target="_blank" rel="noopener noreferrer" class="org-link">Vehant Technologies</a></h3>
      <span class="date-badge">June 2024 – November 2025</span>
    </div>
  </div>
</div>

<ul class="experience-list">
  <li><strong>Streaming Image Quality Enhancement:</strong> Designed and deployed low-latency ISP algorithms tailored to real-time baggage line-scan detectors:
    <ul>
      <li>Adapted CLAHE for streaming line-scan data operating on 16-scanline sliding buffers, resolving spatial boundary artifacts and ensuring neighborhood photometric consistency across frames.</li>
      <li>Implemented edge-enhancement and high-frequency sharpening routines to preserve fine structural contours of complex, overlapping items.</li>
      <li>Developed deep-learning super-resolution models (leveraging EDSR and GAN-based architectures) to recover 4x high-frequency spatial details beyond physical sensor resolution limits.</li>
    </ul>
  </li>
  <li><strong>Dual-Energy Material Discrimination:</strong> Formulated algorithms leveraging high- and low-energy X-ray absorption profiles to discriminate material composition, providing physical material cues alongside geometric shapes for downstream threat identification.</li>
</ul>

<h2 class="section-heading">
  <span class="section-icon" aria-hidden="true">
    <svg viewBox="0 0 24 24"><path d="M22 10v6M2 10l10-5 10 5-10 5z"></path><path d="M6 12v5c3 3 9 3 12 0v-5"></path></svg>
  </span>
  <span>Education</span>
</h2>

<div class="entry-row">
  <a class="entry-logo-link" href="https://www.linkedin.com/school/indian-institute-of-technology-mandi/" target="_blank" rel="noopener noreferrer" title="IIT Mandi on LinkedIn" aria-label="Indian Institute of Technology (IIT) Mandi">
    <img src="/assets/images/logos/iitmandi.png" alt="Indian Institute of Technology (IIT) Mandi" class="entry-logo" />
  </a>
  <div class="entry-content">
    <div class="item-header">
      <h3><a href="https://www.linkedin.com/school/indian-institute-of-technology-mandi/" target="_blank" rel="noopener noreferrer" class="org-link">Indian Institute of Technology (IIT) Mandi</a></h3>
      <span class="date-badge">August 2022 – May 2024</span>
    </div>
    <div class="item-subtitle">M.Tech in Communication and Signal Processing (Machine Learning Specialization)</div>
  </div>
</div>

<div class="honors-list">
  <span class="honor-tag">
    <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="8" r="7"></circle><polyline points="8.21 13.89 7 23 12 20 17 23 15.79 13.88"></polyline></svg>
    Outstanding Academic Achievement Award
  </span>
  <span class="honor-tag">
    <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="8" r="7"></circle><polyline points="8.21 13.89 7 23 12 20 17 23 15.79 13.88"></polyline></svg>
    Vehant Research Fellowship
  </span>
</div>

<div class="entry-row">
  <a class="entry-logo-link" href="https://www.linkedin.com/school/university-of-engineering-management-uem/" target="_blank" rel="noopener noreferrer" title="UEM Kolkata on LinkedIn" aria-label="University of Engineering and Management (UEM), Kolkata">
    <img src="/assets/images/logos/uem.png" alt="University of Engineering and Management (UEM), Kolkata" class="entry-logo" />
  </a>
  <div class="entry-content">
    <div class="item-header">
      <h3><a href="https://www.linkedin.com/school/university-of-engineering-management-uem/" target="_blank" rel="noopener noreferrer" class="org-link">University of Engineering and Management (UEM), Kolkata</a></h3>
      <span class="date-badge">August 2017 – May 2021</span>
    </div>
    <div class="item-subtitle">B.Tech in Electronics and Communications Engineering</div>
  </div>
</div>

<h2 class="section-heading">
  <span class="section-icon" aria-hidden="true">
    <svg viewBox="0 0 24 24"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"></path><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"></path></svg>
  </span>
  <span>Publications</span>
</h2>

<ul class="experience-list publication-list">
  <li><a href="https://doi.org/10.1117/12.3055597" target="_blank" rel="noopener noreferrer"><strong>Learning-based material preserving dual energy X-ray image super resolution</strong></a><br>
  <strong>Raunav Ghosh</strong>, Renu Rameshan, Arnav Bhavsar<br>
  <em>Proc. SPIE 13464, Pattern Recognition and Prediction XXXVI</em>, 134640Y, May 2025</li>
</ul>

<h2 class="section-heading">
  <span class="section-icon" aria-hidden="true">
    <svg viewBox="0 0 24 24"><polyline points="4 17 10 11 4 5"></polyline><line x1="12" y1="19" x2="20" y2="19"></line></svg>
  </span>
  <span>Technical Toolkit</span>
</h2>

<div class="skill-category">
  <div class="skill-label">Languages</div>
  <div class="skill-tags">
    <span class="skill-tag">Python</span>
    <span class="skill-tag">C++</span>
    <span class="skill-tag">Bash</span>
  </div>
</div>

<div class="skill-category">
  <div class="skill-label">Core & Frameworks</div>
  <div class="skill-tags">
    <span class="skill-tag">PyTorch</span>
    <span class="skill-tag">OpenCV</span>
    <span class="skill-tag">Docker</span>
    <span class="skill-tag">Git</span>
    <span class="skill-tag">Linux</span>
  </div>
</div>

<div class="skill-category">
  <div class="skill-label">AI-Assisted Development</div>
  <div class="skill-tags">
    <span class="skill-tag">GitHub Copilot</span>
    <span class="skill-tag">Claude Code</span>
  </div>
</div>

<div class="skill-category">
  <div class="skill-label">ML & CV</div>
  <div class="skill-tags">
    <span class="skill-tag">Self-Supervised Learning</span>
    <span class="skill-tag">Transformers</span>
    <span class="skill-tag">Contrastive Learning</span>
    <span class="skill-tag">Representation Learning</span>
    <span class="skill-tag">Video Perception</span>
  </div>
</div>

<!-- 
Future sections (uncomment when ready):

<h2 class="section-heading">
  <span class="section-icon" aria-hidden="true">
    <svg viewBox="0 0 24 24"><rect x="2" y="3" width="20" height="14" rx="2" ry="2"></rect><path d="M8 21h8M12 17v-4"></path></svg>
  </span>
  <span>Key Projects</span>
</h2>

<div class="projects-grid">
  <a class="project-card" href="#" aria-label="Project details">
    <div class="project-card-header">
      <div class="project-card-icon" aria-hidden="true">
        <svg viewBox="0 0 24 24"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"></path></svg>
      </div>
      <div>
        <h3 class="project-card-title">Project Name</h3>
        <p class="project-card-description">Brief description of the project, its impact, and technologies used.</p>
      </div>
    </div>
    <div class="project-card-tags">
      <span class="project-card-tag">Python</span>
      <span class="project-card-tag">PyTorch</span>
      <span class="project-card-tag">Transformers</span>
    </div>
  </a>
</div>

<h2 class="section-heading">
  <span class="section-icon" aria-hidden="true">
    <svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><polyline points="14 2 14 8 20 8"></polyline><line x1="16" y1="13" x2="8" y2="13"></line><line x1="16" y1="17" x2="8" y2="17"></line><polyline points="10 9 9 9 8 9"></polyline></svg>
  </span>
  <span>Technical Writing</span>
</h2>

<ul class="post-list">
  <li>
    <a href="#">Article Title</a>
    <time datetime="2024-01-15">Jan 15, 2024</time>
    <p class="excerpt">Brief excerpt or summary of the article...</p>
  </li>
</ul>
-->