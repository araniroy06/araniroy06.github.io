---
layout: page
title: Projects
permalink: /projects/
description: Current and selected research projects across generative AI, unlearning, efficient reasoning, and representation learning.
nav: true
---

<div class="projects-intro">
My research spans controllable and geometry-aware generative models, machine unlearning, efficient generative AI and reasoning, representation learning, and backpropagation-free learning.
</div>

<h2 class="projects-section-title">Current Projects</h2>

<div class="research-project-grid">

<div class="research-project-card">
<div class="project-kicker">LLMs · Unlearning · Procedural Knowledge</div>
<h3>Procedural Knowledge Unlearning in Large Language Models</h3>
<p>Studying how procedural knowledge is represented separately from conceptual knowledge in LLMs, with the goal of selectively unlearning <em>how to perform a task</em> while preserving knowledge of <em>what the underlying concept is</em>.</p>
<div class="project-status">Expected Jan 2027</div>
</div>

<div class="research-project-card">
<div class="project-kicker">Diffusion LMs · Reasoning · Parallel Decoding</div>
<h3>Semantic Reconstruction & Parallel Reasoning in Diffusion Language Models</h3>
<p>Developing a position-relaxed reconstruction objective for masked diffusion language models to improve deep-mask semantic reconstruction and enable more effective parallel decoding on language and reasoning tasks.</p>
<div class="project-status">Expected Dec 2026</div>
</div>

<div class="research-project-card">
<div class="project-kicker">VLMs · Continual Learning · Representations</div>
<h3>Representation-Aware Continual Learning in Vision-Language Models</h3>
<p>Studying whether newly learned tasks are memorized or generalized in vision-language representation spaces, how constraining either behavior affects continual learning, and whether representation-space structure can improve adaptation while reducing catastrophic forgetting.</p>
<div class="project-status">Expected Jan 2027</div>
</div>

</div>

<h2 class="projects-section-title">Selected Research Projects</h2>

<div class="research-project-grid">

<div class="research-project-card">
<div class="project-kicker">Feature Unlearning · Diffusion · arXiv 2026</div>
<h3>What, Where, and How — Visual Feature Unlearning</h3>
<p>Characterizing the geometry, transferability, and semantic entanglement of fine-grained visual features across text representations, attention layers, and denoising timesteps, and developing a training-free closed-form framework for selectively removing visual attributes while preserving parent concepts and unrelated features across T2I and T2V architectures.</p>
<a class="project-link" href="https://arxiv.org/abs/2612.02745" target="_blank" rel="noopener">Paper →</a>
</div>

<div class="research-project-card">
<div class="project-kicker">Controllable Generation · NeurIPS 2026</div>
<h3>HEART</h3>
<p>Training-free fine-grained subject and attribute control using the intrinsic hyperspherical geometry of text-conditioning representations and Kent-representation traversal.</p>
<a class="project-link" href="https://arxiv.org/abs/2605.07973" target="_blank" rel="noopener">Paper →</a>
<a class="project-link project-link-secondary" href="https://github.com/araniroy06/HEART/tree/main" target="_blank" rel="noopener">Code →</a>
</div>

<div class="research-project-card">
<div class="project-kicker">Concept Unlearning · NeurIPS 2025 Spotlight</div>
<h3>CURE</h3>
<p>Fast, training-free concept erasure through closed-form cross-attention weight editing with orthogonal projection and spectral representation geometry.</p>
<a class="project-link" href="https://proceedings.neurips.cc/paper_files/paper/2025/hash/769736dfbf6a1f64b4d2ab5c82c3d5e2-Abstract-Conference.html" target="_blank" rel="noopener">Paper →</a>
<a class="project-link project-link-secondary" href="https://github.com/ShristiDasBiswas/CURE-Concept-Unlearning-via-Orthogonal-Representation-Editing-in-Diffusion-Models" target="_blank" rel="noopener">Code →</a>
</div>

<div class="research-project-card">
<div class="project-kicker">Compression · Efficient Diffusion</div>
<h3>SlimDiff</h3>
<p>Activation-guided, timestep-aware, operator-aware low-rank compression for diffusion models, with approximately 35% faster inference and about 100M parameters removed.</p>
<a class="project-link" href="https://arxiv.org/abs/2509.21498" target="_blank" rel="noopener">Paper →</a>
</div>

<div class="research-project-card">
<div class="project-kicker">Local Learning · WACV 2026</div>
<h3>Backpropagation-Free Learning</h3>
<p>Direct Feedback Alignment combined with structured low-rank geometry and orthogonality-preserving updates for scalable local learning.</p>
<a class="project-link" href="https://openaccess.thecvf.com/content/WACV2026/html/Roy_Feedback_Alignment_Meets_Low-Rank_Manifolds_A_Structured_Recipe_for_Local_WACV_2026_paper.html" target="_blank" rel="noopener">WACV Paper →</a>
<a class="project-link project-link-secondary" href="https://sites.google.com/view/wicv-cvpr-2025/program/accepted-papers?authuser=0" target="_blank" rel="noopener">WiCV / CVPRW →</a>
</div>

<div class="research-project-card">
<div class="project-kicker">Hardware–Algorithm Co-design · ISCAS 2025</div>
<h3>AlphaBlend</h3>
<p>Mixed-alphabet-set multipliers and quantization for efficient DNN workloads, connecting hardware efficiency directly to model design.</p>
<a class="project-link" href="https://doi.org/10.1109/ISCAS56072.2025.11043242" target="_blank" rel="noopener">Paper →</a>
</div>

</div>
