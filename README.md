<div align="center">

# 🎬 Awesome-Code2Video

### *Code-to-Video Generation: Paradigms, Agents, Systems, and Evaluation*

<img src="images/logo_strip.png" alt="Participating Institutions (15 Affiliations)" width="96%"/>

<br>

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b?style=flat-square&logo=adobeacrobatreader&logoColor=white)](paper/preprint.pdf)
[![ResearchGate](https://img.shields.io/badge/Preprint-ResearchGate-00CCBB?style=flat-square&logo=researchgate&logoColor=white)](https://www.researchgate.net/publication/419017392_Code-to-Video_Generation_Paradigms_Agents_Systems_and_Evaluation)
[![Papers 287](https://img.shields.io/badge/Papers-287-6d28d9?style=flat-square)](#papers)
[![Benchmarks 26](https://img.shields.io/badge/Benchmarks-26-0e7490?style=flat-square)](#datasets-benchmarks--substrates)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/jqtangust/Awesome-Code2Video?style=flat-square&logo=github&color=ffd700)](https://github.com/jqtangust/Awesome-Code2Video/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/jqtangust/Awesome-Code2Video?style=flat-square&color=blue)](https://github.com/jqtangust/Awesome-Code2Video/commits)

**A curated living index of 287 papers, 26 benchmarks, and 9 executable rendering substrates bridging program synthesis, computer graphics, and generative video.**

[📄 Paper (PDF)](paper/preprint.pdf) · [🔬 ResearchGate](https://www.researchgate.net/publication/419017392_Code-to-Video_Generation_Paradigms_Agents_Systems_and_Evaluation) · [📚 BibTeX](paper/refs.bib) · [🗺️ Taxonomy](#️-taxonomy--code-to-pixel-spectrum) · [🎬 Showcases](#-visual-showcases) · [📊 Benchmarks](#datasets-benchmarks--substrates) · [🤝 Contribute](CONTRIBUTING.md)

<br>

<img src="images/teaser.png" alt="Code-to-Video Generation at a Glance" width="100%"/>

</div>

---

> [!IMPORTANT]
> **We warmly welcome community contributions to keep this list comprehensive and up to date!**
>
> - 📝 Submit missing papers, benchmarks, or code repos via [Issue Form](https://github.com/jqtangust/Awesome-Code2Video/issues/new?template=add_paper.yml) or [Pull Request](https://github.com/jqtangust/Awesome-Code2Video/pulls)
> - 🏷️ Suggest venue updates when arXiv preprints are accepted to peer-reviewed venues
> - 💬 Reach out via [Contact](#️-contact) for collaborations or discussion

## ✨ Survey Highlights

| Pillar | Core Takeaway from 285 Curated Works |
|--------|--------------------------------------|
| **1. Unified Control Spectrum (L0–L5)** | Video synthesis is not a binary split between code and diffusion; it spans **state ownership** (neural weights vs. symbolic code) and **appearance rendering** (diffusion vs. deterministic graphics). |
| **2. Hybrid Proxy Trade-Offs** | Higher 3D proxy detail is *not* always better: coarse proxies preserve natural human motion, medium proxies enforce rigid layout/contact, and **Early-Step Conditioning** prevents CGI appearance leakage. |
| **3. Inverse Video-to-Code Reality** | Pixel similarity does not imply maintainability—reconstructed scripts that look identical often break under follow-up edits (*ReelCodeBench*), motivating explicit modularity and edit-after-rebuild metrics. |
| **4. Acute Verification Gap (1 / 26)** | Across 26 primary benchmarks, **21** measure visual similarity, yet only **1** (*MotionGraphicsBench*; 2 with *EditLoop* cache checks) enforces behavioral programmatic assertions—opening a major frontier for visual unit testing. |

## 🔥 News

- **[2026.12.16]** 🆕 Added [DominoPlanner](https://arxiv.org/abs/2612.02403) and [3DCodeVerse](https://arxiv.org/abs/2610.22341) from community contributions ([#1](https://github.com/jqtangust/Awesome-Code2Video/issues/1), [#2](https://github.com/jqtangust/Awesome-Code2Video/issues/2)).
- **[2026.12.11]** 🚀 Released the official [Awesome-Code2Video](https://github.com/jqtangust/Awesome-Code2Video) repository with all **285 verified references**, **26 primary benchmarks**, **9 executable substrates**, the [survey PDF](paper/preprint.pdf), and complete [BibTeX](paper/refs.bib).
- **[2026.12.09]** 🎉 Our survey preprint *Code-to-Video Generation: Paradigms, Agents, Systems, and Evaluation* is live on [ResearchGate](https://www.researchgate.net/publication/419017392_Code-to-Video_Generation_Paradigms_Agents_Systems_and_Evaluation).

## 📚 Contents

- [✨ Survey Highlights](#-survey-highlights)
- [🔥 News](#-news)
- [🗺️ Taxonomy & Code-to-Pixel Spectrum](#️-taxonomy--code-to-pixel-spectrum)
- [🎬 Visual Showcases](#-visual-showcases)
- [📚 Papers (287 Curated References)](#papers)
  - [🧮 STEM & Educational Animation (23)](#stem) · [🎨 Web (32)](#web-vector) · [🎬 Procedural 3D CGI (41)](#3d-cgi) · [📽️ Academic Paper Talks (17)](#talks-edit) · [🌍 Hybrid Code-to-Proxy Pipelines & Executable Code World Models (63)](#hybrid-world) · [🔄 Inverse Video-to-Code (36)](#inverse) · [⚙️ Agent Harnesses (36)](#agents-rl) · [🎞️ Pixel Video Diffusion (39)](#foundations)
- [📊 Datasets, Benchmarks & Substrates](#datasets-benchmarks--substrates) — 📊 Benchmarks (26) · 🛠️ Executable Substrates & DSLs (9)
- [📖 Citation](#-citation)
- [🤝 How to Contribute](#-how-to-contribute)
- [📄 License](#-license)
- [✨ Star History](#-star-history)
- [✉️ Contact](#️-contact)

## 🗺️ Taxonomy & Code-to-Pixel Spectrum

<div align="center">
  <img src="images/taxonomy.png" alt="Architectural Taxonomy of Code-to-Video Generation" width="100%"/>
  <br><br>
  <img src="images/paradigm.png" alt="Three-Layer Architectural Stack and Six-Level Code-to-Pixel Spectrum" width="100%"/>
</div>

## 🎬 Visual Showcases

<details open>
<summary><strong>🌐 Six Deployment Regimes of Code-to-Video Generation</strong></summary>
<br>
<div align="center">
  <img src="images/applications.png" alt="Six Deployment Regimes of Code-to-Video Generation" width="100%"/>
</div>
</details>

<details>
<summary><strong>💻 Direct Programmatic Synthesis: Exact LaTeX vs. Diffusion Failure, Data Reels &amp; Symbolic Patching</strong></summary>
<br>
<div align="center">
  <img src="images/code_showcase.png" alt="Direct Programmatic Synthesis Showcase" width="100%"/>
</div>
</details>

<details>
<summary><strong>🧊 Hybrid Code-to-Proxy Pipelines: 3D White-Model Drafts &amp; Pre-Synthesis Physics Gating</strong></summary>
<br>
<div align="center">
  <img src="images/proxy_showcase.png" alt="Hybrid Proxy Showcase" width="100%"/>
</div>
</details>

---

### Papers

| Badge / Marker | Meaning |
|----------------|---------|
| ![arXiv](https://img.shields.io/badge/arXiv-red) | Preprint on arXiv (`YYYY.MM`) |
| ![Published](https://img.shields.io/badge/Published-blue) | Published at a peer-reviewed conference or journal |
| ![Engine](https://img.shields.io/badge/Engine%20%2F%20Report-teal) | Open-source rendering engine, DSL, or technical report |
| ![Domain](https://img.shields.io/badge/Domain-purple) | Survey taxonomy cluster |
| ![Topic](https://img.shields.io/badge/Topic-green) | Key technical focus (`Manim`, `Hybrid Proxy`, `Code World Model`, `RL`, `Benchmark`, etc.) |
| ⭐ | Highlighted milestone work featured in the survey taxonomy &amp; timeline |

<a id="stem"></a>
<details open>
<summary><strong>🧮 STEM & Educational Animation (23)</strong></summary>

<table style="width: 100%;">
  <colgroup>
    <col>
    <col style="width: auto;">
    <col style="width: auto;">
  </colgroup>
  <thead>
    <tr>
      <th>Paper</th>
      <th>Domain &amp; Tags</th>
      <th>Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations</strong><br><sub>Xin Zhang, Tujie Xu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.25444">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ ManimCode: Learning Visual Self-Correction for Educational Animation</strong><br><sub>Zhengyang Liang &amp; Lizi Liao</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Manim-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.08294">Paper</a><br><a href="https://liang-zhengyang.github.io/manimcode/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>From Content Generation to Learning Support: Pedagogy-Guided Generative Video Tutors for STEM Learning</strong><br><sub>Xinchen Ma, Shuimu Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.24083">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>KnowVis: Knowledge-Centric Visual Summarization for Video Lectures</strong><br><sub>Yi Xu, Yifan Hou et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.03742">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SGA: Plug&amp;Play Geometric Verification for Educational Video Synthesis</strong><br><sub>Jhon Lopez, Carlos Hinojosa et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.18116">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ManimAgent: Self-Evolving Multimodal Agents for Visual Education</strong><br><sub>Wenjia Jiang, Zongyuan Cai et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Manim-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2606.30296">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Are Video Models Zero-Shot Learners and Reasoners in Education? EduVideoBench, A Knowledge-Skills-Attitude Benchmark for Educational Video Generation</strong><br><sub>Unggi Lee, Hoyoung Ahn et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.26918">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ALGOGEN: Tool-Generated Verifiable Traces for Reliable Algorithm Visualization</strong><br><sub>Kunpeng Liao, Yuexiao Ma et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.12159">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ANVIL: Analogies and Videos for Lecturers</strong><br><sub>Yuri Noviello, Anastasiia Birillo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.16295">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Training and Agentic Inference Strategies for LLM-based Manim Animation Generation</strong><br><sub>Ravidu Suien Rammuni Silva, Ahmad Lotfi et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Manim-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2604.18364">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>LLM2Manim: Pedagogy-Aware AI Generation of STEM Animations</strong><br><sub>Aastha Joshi, Hongyi Ke et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Manim-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2604.05266">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Speech-Synchronized Whiteboard Generation via VLM-Driven Structured Drawing Representations</strong><br><sub>Suraj Prasad &amp; Pinak Mahapatra</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.25870">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.02-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Beyond End-to-End Video Models: An LLM-Based Multi-Agent System for Educational Video Generation</strong><br><sub>Lingyong Yan, Jiulong Wu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2602.11790">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.01-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysicsSolutionAgent: Towards Multimodal Explanations for Numerical Physics Problem Solving</strong><br><sub>Aditya Thole, Anmol Agrawal et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2601.13453">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Resource-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ManimBench: Render-Verified Benchmark for Programmatic Mathematical Animation</strong><br><sub>Rammuni Silva</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Manim-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://manimbench.site/">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.12-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>TeachMaster: Generative Teaching via Code</strong><br><sub>Yuheng Wang, Runde Yang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2601.04204">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Manim for STEM Education: Visualizing Complex Problems Through Animation</strong><br><sub>Christina Zhang</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Manim-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2510.01187">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICML-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Code2Video: A Code-centric Paradigm for Educational Video Generation</strong><br><sub>Yanzhe Chen, Kevin Qinghong Lin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2510.01174">Paper</a><br><a href="https://github.com/showlab/Code2Video">Code</a><br><a href="https://showlab.github.io/Code2Video/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Manimator: Transforming Research Papers into Visual Explanations</strong><br><sub>Samarth P, Vyoman Jain et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Manim-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2507.14306">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>From Formulas to Figures: How Visual Elements Impact User Interactions in Educational Videos</strong><br><sub>Wolfgang Gritz, Hewi Salih et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2505.01753">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>EducationQ: Evaluating LLMs&#x27; Teaching Capabilities Through Multi-Agent Dialogue Framework</strong><br><sub>Yao Shi, Rongkeng Liang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2504.14928">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ACL-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ TheoremExplainAgent: Towards Video-based Multimodal Explanations for LLM Theorem Understanding</strong><br><sub>Max Ku, Thomas Chong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2502.19400">Paper</a><br><a href="https://github.com/TIGER-AI-Lab/TheoremExplainAgent">Code</a><br><a href="https://tiger-ai-lab.github.io/TheoremExplainAgent/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/EMNLP-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VisualEDU: A Benchmark for Assessing Coding and Visual Comprehension through Educational Problem-Solving Video Generation</strong><br><sub>Hao Chen, Tianyu Shi et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/STEM--Education-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://aclanthology.org/2025.findings-emnlp.887/">Paper</a></td>
    </tr>
  </tbody>
</table>

</details>

<a id="web-vector"></a>
<details>
<summary><strong>🎨 Web, Vector, Motion Graphics & Data Storytelling (32)</strong></summary>

<table style="width: 100%;">
  <colgroup>
    <col>
    <col style="width: auto;">
    <col style="width: auto;">
  </colgroup>
  <thead>
    <tr>
      <th>Paper</th>
      <th>Domain &amp; Tags</th>
      <th>Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ CodingVBench: Rethinking Video Quality Evaluation Beyond Generative Models</strong><br><sub>Yuxia Zhu, Junhan Zhu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.36927">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ ReelCodeBench: Can Frontier LLMs Edit What They Rebuild?</strong><br><sub>Hohin Kwan, Hongyu Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.36565">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation</strong><br><sub>Xuanyu Zheng, Luoyuan Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.34237">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Shaderous: A Browser-based Hydrodynamics Code for Physics Research and Teaching</strong><br><sub>James Guillochon</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.31162">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>StudioBench: Benchmarking Agentic Multimodal Large Language Models for Productive Audiovisual Creation</strong><br><sub>Xinglong Xu, Yuxia Zhu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.28902">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PromptPoseFX: Authoring Pose-Driven Visual Effects through Augmented Prompting and Interactive Refinement</strong><br><sub>Kexin Zheng, Hui Ye et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.20485">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ MotionGraphicsBench: Evaluating Motion Graphics Generation with Programmatic Verification</strong><br><sub>Jiaju Ma, Ashvini Kumar Jindal et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.10592">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AnimWeb-Bench: Benchmarking Animated Webpage Code Generation from Videos</strong><br><sub>Zhongyi Zhang, Jingyu Xiao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.09769">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ VibeVideoBench: Evaluating Multimodal Agents on Code-Driven Video Generation</strong><br><sub>Muxi Diao, Wenbin Xu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.35864">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Code2Video-Compass: A Comprehensive Benchmark for General-Purpose Code-Based Video Generation across T2V, I2V, and V2V</strong><br><sub>Zhenghan Chen, Zekai Shao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.28416">Paper</a><br><a href="https://github.com/code2video-compass/Code2Video-Compass">Code</a><br><a href="https://code2video-compass.github.io/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>DataVista: Diagnosing Multimodal LLMs on Data Video Understanding</strong><br><sub>Yupeng Xie, Zhenyang Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.11993">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>DataMagic: Authoring Data Videos through Declarative Multi-Agent Orchestration</strong><br><sub>Yupeng Xie, Zhenyang Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.33403">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Harnessing LLMs Without Surrendering Control: Delegation Boundaries in Visual Data Storytelling Authoring</strong><br><sub>Zhuojun Jiang, Yuki Ueno et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.25700">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.08-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>DVBench: Benchmarking MLLMs for Understanding Dynamic Charts and Narratives in Data Videos</strong><br><sub>Bomiao Wang, Zekai Shao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2608.29711">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Animation2Code: Evaluating Temporal Visual Reasoning in Video-to-Code Generation</strong><br><sub>Anya Ji, Abhijith Varma Mudunuri et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2606.28593">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ VAnim: Rendering-Aware Sparse State Modeling for Structure-Preserving Vector Animation</strong><br><sub>Guotao Liang, Zhangcheng Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.01517">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ DATAREEL: Automated Data-Driven Video Story Generation with Animations</strong><br><sub>Ridwan Mahbub, Syem Aziz et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2604.25220">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ LottieGPT: Tokenizing Vector Animation for Autoregressive Generation</strong><br><sub>Junhao Chen, Kejun Gao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2604.11792">Paper</a><br><a href="https://github.com/yisuanwang/LottieGPT">Code</a><br><a href="https://lottiegpt.github.io/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>OmniLottie: Generating Vector Animations via Parameterized Lottie Tokens</strong><br><sub>Yiying Yang, Wei Cheng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.02138">Paper</a><br><a href="https://github.com/OpenVGLab/OmniLottie">Code</a><br><a href="https://openvglab.github.io/OmniLottie/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.01-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SketchDynamics: Exploring Free-Form Sketches for Dynamic Intent Expression in Animation Generation</strong><br><sub>Boyu Li, Lin-Ping Yuan et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2601.20622">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.12-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Vector Prism: Animating Vector Graphics by Stratifying Semantic Structure</strong><br><sub>Jooyeol Yun &amp; Jaegul Choo</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2512.14336">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AI Co-Artist: A LLM-Powered Framework for Interactive GLSL Shader Animation Evolution</strong><br><sub>Kamer Ali Yuksel &amp; Hassan Sawaf</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2512.08951">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Decomate: Leveraging Generative Models for Co-Creative SVG Animation</strong><br><sub>Jihyeon Park, Jiyoon Myung et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.06297">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MG-Gen: Single Image to Motion Graphics Generation</strong><br><sub>Takahiro Shirakawa, Tomoyuki Suzuki et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2504.02361">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/SIGGRAPH-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MoVer: Motion Verification for Motion Graphics Animations</strong><br><sub>Jiaju Ma &amp; Maneesh Agrawala</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2502.13372">Paper</a><br><a href="https://github.com/jama1017/MoVer">Code</a><br><a href="https://mover-dsl.github.io/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.02-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Reflecting on Design Paradigms of Animated Data Video Tools</strong><br><sub>Leixian Shen, Haotian Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2502.04801">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.01-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MDSF: Context-Aware Multi-Dimensional Data Storytelling Framework based on Large language Model</strong><br><sub>Chengze Zhang, Changshan Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2501.01014">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/IEEE%20TVCG-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Data Playwright: Authoring Data Videos with Annotated Narration</strong><br><sub>Leixian Shen, Haotian Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2410.03093">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/IEEE%20VIS-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>From Data to Story: Towards Automatic Animated Data Video Creation with LLM-based Multi-Agent Systems</strong><br><sub>Leixian Shen, Haotian Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2408.03876">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Kinetic Typography Diffusion Model</strong><br><sub>Seonmi Park, Inhwan Bae et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2407.10476">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VisConductor: Affect-Varying Widgets for Animated Data Storytelling in Gesture-Aware Augmented Video Presentation</strong><br><sub>Temiloluwa Femi-Gege, Matthew Brehmer et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2406.17986">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/DIS-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Keyframer: Empowering Animation Design using Large Language Models</strong><br><sub>Tiffany Tseng, Ruijia Cheng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Web--Vector--Data-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2402.06071">Paper</a></td>
    </tr>
  </tbody>
</table>

</details>

<a id="3d-cgi"></a>
<details>
<summary><strong>🎬 Procedural 3D CGI, Game Engines & Physics-Simulation Video (41)</strong></summary>

<table style="width: 100%;">
  <colgroup>
    <col>
    <col style="width: auto;">
    <col style="width: auto;">
  </colgroup>
  <thead>
    <tr>
      <th>Paper</th>
      <th>Domain &amp; Tags</th>
      <th>Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>BlenderFaceBench: Evaluating Multimodal Coding Agents on Interactive Fine-Grained 3D Head Reconstruction</strong><br><sub>Haochen Zhao, Yuanmeng Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.36353">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes</strong><br><sub>Ruibing Wang, Congyue Zhou et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.36206">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Asset4D-Bench: Benchmarking Coding Agents for Editable 3D and 4D Reconstruction</strong><br><sub>Chengyi Sun, Deyuan Liu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.33728">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MAGPIE: Agentic Multi-Reference Image Generation via Executable Scene Construction</strong><br><sub>Yifan Dai, Daili Hua et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.32462">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video</strong><br><sub>Bowen Xue, Saeed Hadadan et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.25340">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MAVE: Reconstructing Editable 3D Blockouts from Film Shots</strong><br><sub>Yifan Chang, Jian Yang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.22464">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VibePrevisBench: Evaluating Agentic Coding for 4D Scene Generation in Blender</strong><br><sub>Yuzhe Chen, Muxi Diao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Hybrid%20Proxy-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.15789">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Cinematize from Unreal: Agentic Choreography for Controllable World Simulation</strong><br><sub>Zifan Song, Caihua Shan et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.38468">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FilmFlow: Agentic System for 3D Virtual Film Cinematography</strong><br><sub>Yiming Zhang, Jiarui Guo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.30753">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>3DCodeVerse: Exploring 3D Worlds as Code</strong><br><sub>Yipeng Gao, Ziyao Zeng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.22341">Paper</a><br><a href="https://github.com/gaoypeng/3dcodeverse">Code</a><br><a href="https://3dcodeverse.com">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CineRecon: Benchmarking Frontier Models for Agentic Cinematic Reconstruction</strong><br><sub>Jialei Wang, Zehan Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.16577">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ BVB: Benchmarking Agentic Video Understanding via Programmatic Reconstruction in Blender</strong><br><sub>Yolo Y. Tang, Daiki Shimada et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.15478">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>3DHarnessBench: Probing Agentic 3D-to-Code Capabilities of Frontier Vision-Language Models</strong><br><sub>Ling Liu, Bingchen Gong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.06535">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.08-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ViSculpt: Visual-Centric Agentic Geometry Editing</strong><br><sub>Bo Pang, Jiaqi Pan et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2608.24169">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Nova3D: Code-Native Generation of Programmable 3D Assets</strong><br><sub>Nimra Noor, Muhammad Bilal et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.22738">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SimWorlds: A Multi-Agent System for Dynamic 3D Scene Creation</strong><br><sub>Chunjiang Liu, Xiaoyuan Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.01766">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>3D-CoS: A New 3D Reconstruction Paradigm Based on VLM Code Synthesis</strong><br><sub>Yuhao Wang, Puyi Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2606.10478">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Thinking in Blender: Staged Executable Inverse Graphics with Vision-Language Models</strong><br><sub>Guangzhao He, Rundong Luo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2606.02580">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhotoFlow: Agentic 3D Virtual Photography Missions</strong><br><sub>Jiarui Guo, Haojia Wei et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.23771">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PRISM: A Benchmark for Programmatic Spatial-Temporal Reasoning</strong><br><sub>Qiran Zhang, Yuheng Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.19382">Paper</a><br><a href="https://github.com/positionprivacy/PRISM">Code</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ProcFunc: Function-Oriented Abstractions for Procedural 3D Generation in Python</strong><br><sub>Alexander Raistrick, Karhan Kayan et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2604.26943">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.02-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ VisPhyWorld: Probing Physical Reasoning via Code-Driven Video Reconstruction</strong><br><sub>Jiarong Liang, Max Ku et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2602.13294">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.01-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>EZBlender: Efficient 3D Editing with Plan-and-ReAct Agent</strong><br><sub>Hao Wang, Wenhui Zhu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2601.07143">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.12-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MoReGen: Multi-Agent Motion-Reasoning Engine for Code-based Text-to-Video Synthesis</strong><br><sub>Xiangyu Bai, He Liang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2512.04221">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FilmSceneDesigner: Chaining Set Design for Procedural Film Scene Generation</strong><br><sub>Zhifeng Xie, Keyi Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.19137">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.08-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MeshCoder: LLM-Powered Structured Mesh Code Generation from Point Clouds</strong><br><sub>Bingquan Dai, Li Ray Luo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2508.14879">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.08-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>LL3M: Large Language 3D Modelers</strong><br><sub>Sining Lu, Guan Chen et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2508.08228">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MORSE-500: A Programmatically Controllable Video Benchmark to Stress-Test Multimodal Reasoning</strong><br><sub>Zikui Cai, Andrew Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2506.05523">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>BlenderGym: Benchmarking Foundational Model Systems for Graphics Editing</strong><br><sub>Yunqi Gu, Ian Huang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2504.01786">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.01-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FilmAgent: A Multi-Agent Framework for End-to-End Film Automation in Virtual 3D Spaces</strong><br><sub>Zhenran Xu, Longyue Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2501.12909">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CAD-Recode: Reverse Engineering CAD Code from Point Clouds</strong><br><sub>Danila Rukhovich, Elona Dupont et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2412.14042">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>LayoutVLM: Differentiable Optimization of 3D Layout via Vision-Language Models</strong><br><sub>Fan-Yun Sun, Weiyu Liu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2412.02193">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Scene Co-pilot: Procedural Text to Video Generation with Human in the Loop</strong><br><sub>Zhaofang Qian, Abolfazl Sharifi et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2411.18644">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.08-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Kubrick: Multimodal Agent Collaborations for Synthetic Video Generation</strong><br><sub>Liu He, Yizhi Song et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2408.10453">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CityCraft: A Real Crafter for 3D City Generation</strong><br><sub>Jie Deng, Wenhao Chai et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2406.04983">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ECCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>BlenderAlchemy: Editing 3D Graphics with Vision-Language Models</strong><br><sub>Ian Huang, Guandao Yang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2404.17672">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SceneX: Procedural Controllable Large-scale Scene Generation</strong><br><sub>Mengqi Zhou, Yuxi Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2403.15698">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICML-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code</strong><br><sub>Ziniu Hu, Ahmet Iscen et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2403.01248">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Holodeck: Language Guided Generation of 3D Embodied AI Environments</strong><br><sub>Yue Yang, Fan-Yun Sun et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2312.09067">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/3DV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>3D-GPT: Procedural 3D Modeling with Large Language Models</strong><br><sub>Chunyi Sun, Junlin Han et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2310.12945">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Infinite Photorealistic Worlds Using Procedural Generation</strong><br><sub>Alexander Raistrick, Lahav Lipson et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/3D--CGI--Physics-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2306.09310">Paper</a></td>
    </tr>
  </tbody>
</table>

</details>

<a id="talks-edit"></a>
<details>
<summary><strong>📽️ Academic Paper Talks, Slides & Programmatic Video Editing (17)</strong></summary>

<table style="width: 100%;">
  <colgroup>
    <col>
    <col style="width: auto;">
    <col style="width: auto;">
  </colgroup>
  <thead>
    <tr>
      <th>Paper</th>
      <th>Domain &amp; Tags</th>
      <th>Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing</strong><br><sub>Zhenghan Chen, Zekai Shao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.41298">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>GoldiBench: Right Tools, Wrong Amount -- Benchmarking Agents on Effect Judgement in Professional Editing</strong><br><sub>Wang Yang, Xinpeng Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.31590">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AdProducer: Towards Agentic Advertising Video Generation</strong><br><sub>Kunyang Li, Chaoyang Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.31466">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>EditJudge-Bench: Auditing VLM Image-Edit Judges with Synthetic Ground Truth</strong><br><sub>Jens Parslov, Marco Schouten et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.12524">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>A Good Talk Does not Look Like a Summary, It Teaches You! Measuring Takeaways from Paper-to-Video Talks</strong><br><sub>Ishani Mondal, Aparna Garimella et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Paper--to--Video-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2606.28531">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PresentAgent-2: Towards Generalist Multimodal Presentation Agents</strong><br><sub>Wei Wu, Ziyang Xu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.11363">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CutClaw: Agentic Hours-Long Video Editing via Music Synchronization</strong><br><sub>Shifang Zhao, Yihan Hu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.29664">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.01-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Attend to what I say: Highlighting relevant content on slides</strong><br><sub>Megha Mariam K M &amp; C. V. Jawahar</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2601.10244">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PresentCoach: Dual-Agent Presentation Coaching through Exemplars and Interactive Feedback</strong><br><sub>Sirui Chen, Jinsong Zhou et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.15253">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Paper2Video: Automatic Video Generation from Scientific Papers</strong><br><sub>Zeyu Zhu, Kevin Qinghong Lin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Paper--to--Video-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2510.05096">Paper</a><br><a href="https://github.com/showlab/Paper2Video">Code</a><br><a href="https://showlab.github.io/Paper2Video/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Prompt-Driven Agentic Video Editing System: Autonomous Comprehension of Long-Form, Story-Driven Media</strong><br><sub>Zihan Ding, Xinyi Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2509.16811">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VideoAgent: Personalized Synthesis of Scientific Videos</strong><br><sub>Xiao Liang, Bangxin Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2509.11253">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PresentAgent: Multimodal Agent for Presentation Video Generation</strong><br><sub>Jingwei Shi, Zeyu Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2507.04036">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/EMNLP-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PPTAgent: Generating and Evaluating Presentations Beyond Text-to-Slides</strong><br><sub>Hao Zheng, Xinyan Guan et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2501.03936">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AutoPresent: Designing Structured Visuals from Scratch</strong><br><sub>Jiaxin Ge, Zora Zhiruo Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2501.00912">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/UIST-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Papeos: Augmenting Research Papers with Talk Videos</strong><br><sub>Tae Soo Kim, Matt Latzke et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Paper--to--Video-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2308.15224">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2022.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Pre-Avatar: An Automatic Presentation Generation Framework Leveraging Talking Avatar</strong><br><sub>Aolan Sun, Xulong Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Talks--NLE--Editing-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2210.06877">Paper</a></td>
    </tr>
  </tbody>
</table>

</details>

<a id="hybrid-world"></a>
<details open>
<summary><strong>🌍 Hybrid Code-to-Proxy Pipelines & Executable Code World Models (63)</strong></summary>

<table style="width: 100%;">
  <colgroup>
    <col>
    <col style="width: auto;">
    <col style="width: auto;">
  </colgroup>
  <thead>
    <tr>
      <th>Paper</th>
      <th>Domain &amp; Tags</th>
      <th>Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.12-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond</strong><br><sub>Xinye Li, Liuzhou Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Survey%20%2F%20Review-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2612.02428">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.12-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>DominoPlanner: Making Physical Dynamics Programmable in Video Generation</strong><br><sub>Jinfa Huang, Yusheng Xie et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Hybrid%20Proxy-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2612.02403">Paper</a><br><a href="https://github.com/inFaaa/DominoPlanner">Code</a><br><a href="https://infaaa.github.io/DominoPlanner/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.12-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Code World Models: Architectures, Capabilities, and Evaluation</strong><br><sub>Yuqi Li, Zike Wu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2612.01249">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.12-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FastCWM: Streaming Code World Models That Learn from Their Own Renders</strong><br><sub>Hao Wu, Fan Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2612.01144">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering</strong><br><sub>Hongjin Chen, Liangwei Qin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.41729">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Mundo: Towards Customizable World Models</strong><br><sub>Yihang Luo, Zunnan Xu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.37932">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory</strong><br><sub>Ming Lin, Li Yin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.37359">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation</strong><br><sub>Mingju Gao, Zhaoxu Sun et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.37090">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation</strong><br><sub>Ziyuan Zhao, Yuxuan Wu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.37049">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CamCanvas: Absolute Camera Placement in Video World Models</strong><br><sub>Haoyang Chen &amp; Caiwen Ding</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.36476">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MaLiang: Painting Playable Game Worlds from Numbers</strong><br><sub>Zhiyang Deng, Shushan Xu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.35782">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model</strong><br><sub>Yao Tong, Jiaxin Qi et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.35702">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VideoCoS: When Do Executable World States Help Video Reasoning and Generation?</strong><br><sub>Shoubin Yu, Daeun Lee et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.35375">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies</strong><br><sub>Yipengjing Sun, Chenyang Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.34940">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ProxyGenBench: Benchmarking Proxy-Guided Video Generation</strong><br><sub>Zhenchen Tang, Haolin Lu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Hybrid%20Proxy-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.34457">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ PhysMend: Verification-Guided Program Refinement for Physics-Aware Video Generation</strong><br><sub>Meilong Xu, Ziyi Zhao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.32821">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Simulator-as-Proxy World Model for Robot Manipulation</strong><br><sub>Tingting Liao, Mingjia Huo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Hybrid%20Proxy-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.32786">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>A Mesh to Remember: Persistent Appearance for Interactive Video Worlds</strong><br><sub>Joonghyuk Shin, Alex Trevithick et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.32445">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Eidetic Code World Model</strong><br><sub>Wenqing Tian, Zijian Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.28878">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Coda-DaVinci: Reimagining Video Generation with Code2Video</strong><br><sub>Yiyan Ji, Qixun Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.26595">Paper</a><br><a href="https://coda-davinci.github.io/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds</strong><br><sub>Runze Wang, Fei Zha et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.25838">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Code World Model 2.0: Towards Infinite Controllable Video Generation</strong><br><sub>Ruoyu Wang, Hao Zhong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.22925">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VAHBench: A Harness Benchmark for Agentic Long-Video Generation</strong><br><sub>Hongbo Zhang, Liuyang Song et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.20535">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>BWM-Forge: Agentic World Programming for Embodied Intelligence</strong><br><sub>BWM Team</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.16221">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>WorldDraft: If Code Builds the World, Can Video Models Just Render It?</strong><br><sub>Zhiyu Hou, Wen-Jie Shu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Hybrid%20Proxy-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.16217">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CoCode-World: Shared 3D Proxy Representation for Multi-Player World Models</strong><br><sub>Qirui Li, Xin Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Hybrid%20Proxy-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.15602">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysOPSD: Code as Privilege for Physically Plausible Video Generation</strong><br><sub>Harold Haodong Chen, Rui Peng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.12411">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Video-Coder: Reinforcing Agentic Coding for Video Generation</strong><br><sub>Chaoyang Wang, Sicheng Gao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.09894">Paper</a><br><a href="https://github.com/CYWang735/Video-Coder">Code</a><br><a href="https://cywang735.github.io/Video-Coder/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PlayGen2: Learning Real-Time Playable Worlds with Explicit 3D State</strong><br><sub>Jihai Zhang, Yuhan Zhou et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.07867">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Fight World Model: Customizable Combat through Visual Interaction Proxies</strong><br><sub>Jiahua Li, Zixu John et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.40607">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Video Generation Meets Agent Harness: Agentic Video Generation, Agentic World Modeling and Recursive Self-Improvement</strong><br><sub>Liaoyuan Fan, Yuhao Zheng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.40191">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AnyGameRenderer: Entity-Consistent Generative Rendering Across Games and an Entity-Level Benchmark</strong><br><sub>Ruicong Liu, Liangyang Ouyang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.31466">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FluidGen: Physics-Aware Fluid Video Generation via Motion-Guided Post-Training</strong><br><sub>Yang Zheng, Zizhang Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.25660">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Fluid-Gen-Zero: Grounding Pretrained Video Generators in Physics without Training</strong><br><sub>Hong Huang, Yuqiu Liu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.10984">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PROWBench: Do Video Models Render What the Program Specifies?</strong><br><sub>Zheng-Hui Huang, Guixu Lin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.02205">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Asking the World: Generalist Physical Reasoning through Agentic World Modeling and Probing</strong><br><sub>Shenxiang Zeng, Chen Yang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.39135">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FracGen: Learning How Objects Stretch and Tear with Physics-Informed Video Generation</strong><br><sub>Trong-Tung Nguyen, Jiahan Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.38152">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Programmable World Model</strong><br><sub>Zheng-Hui Huang, Guixu Lin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.10540">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.08-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Code World Model: Coding Agent as World Brain</strong><br><sub>Yiwen Chen, Guosheng Lin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2608.25927">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VideoCoCo: Code-as-CoT for Physically-Consistent Video Generation via an Agentic Dual-Engine System</strong><br><sub>Haodong Li, Tianfei Ren et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.27380">Paper</a><br><a href="https://github.com/micky-li-hd/VideoCoCo">Code</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysAgent: Reflective Agentic Physics Control for Physically Plausible Video Generation</strong><br><sub>Qirui Li, Jinkun Hao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.16355">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhyWorld: Physics-Faithful World Model for Video Generation</strong><br><sub>Pu Zhao, Juyi Lin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.19242">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>3DPhysVideo: Consistency-Guided Flow SDE for Video Generation via 3D Scene Reconstruction and Physical Simulation</strong><br><sub>Hwidong Kim, Yunho Kim et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.16795">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Physical Simulator In-the-Loop Video Generation</strong><br><sub>Lin Geng Foo, Mark He Huang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.06408">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>RealWonder: Real-Time Physical Action-Conditioned Video Generation</strong><br><sub>Wei Liu, Ziyu Chen et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.05449">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.02-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Code2World: A GUI World Model via Renderable Code Generation</strong><br><sub>Yuhao Zheng, Li&#x27;an Zhong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2602.09856">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Tech%20Report-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ Code Video Model: Conditioning Video Generation on Code</strong><br><sub>Code Video Model Team</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Hybrid%20Proxy-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://code-video-model.github.io/">Project</a><br><a href="https://github.com/code-video-model/codevideomodel">Code</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysChoreo: Physics-Controllable Video Generation with Part-Aware Semantic Grounding</strong><br><sub>Haoze Zhang, Tianyu Huang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.20562">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ControlHair: Synergizing Physics Simulator and Video Diffusion for Controllable Dynamic Hair Rendering</strong><br><sub>Weikai Lin, Haoxiang Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2509.21541">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysCtrl: Generative Physics for Controllable and Physics-Grounded Video Generation</strong><br><sub>Chen Wang, Chuhao Chen et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2509.20358">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Programmatic Video Prediction Using Large Language Models</strong><br><sub>Hao Tang, Kevin Ellis et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2505.14948">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysGen3D: Crafting a Miniature Interactive World from a Single Image</strong><br><sub>Boyuan Chen, Hanxiao Jiang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2503.20746">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Automated Movie Generation via Multi-Agent CoT Planning</strong><br><sub>Weijia Wu, Zeyu Zhu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2503.07314">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>InfiniCube: Unbounded and Controllable Dynamic 3D Driving Scene Generation with World-Guided Video Models</strong><br><sub>Yifan Lu, Xuanchi Ren et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2412.03934">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhyT2V: LLM-Guided Iterative Self-Refinement for Physics-Grounded Text-to-Video Generation</strong><br><sub>Qiyao Xue, Xiangyu Yin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2412.00596">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICLR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VideoAgent: Self-Improving Video Generation</strong><br><sub>Achint Soni, Sreyas Venkataraman et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2410.10076">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ECCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysGen: Rigid-Body Physics-Grounded Image-to-Video Generation</strong><br><sub>Shaowei Liu, Zhongzheng Ren et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2409.18964">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/SIGGRAPH%20Asia-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Anim-Director: A Large Multimodal Model Powered Agent for Controllable Animation Video Generation</strong><br><sub>Yunxin Li, Haoyuan Shi et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2408.09787">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Mora: Enabling Generalist Video Generation via A Multi-Agent Framework</strong><br><sub>Zhengqing Yuan, Yixin Liu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2403.13248">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AesopAgent: Agent-driven Evolutionary System on Story-to-Video Production</strong><br><sub>Jiuniu Wang, Zehua Du et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2403.07952">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ GPT4Motion: Scripting Physical Motions in Text-to-Video Generation via Blender-Oriented GPT Planning</strong><br><sub>Jiaxi Lv, Yi Huang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2311.12631">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICLR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>LLM-grounded Video Diffusion Models</strong><br><sub>Long Lian, Baifeng Shi et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2309.17444">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/COLM-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VideoDirectorGPT: Consistent Multi-scene Video Generation via LLM-Guided Planning</strong><br><sub>Han Lin, Abhay Zala et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Hybrid--World--Models-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2309.15091">Paper</a></td>
    </tr>
  </tbody>
</table>

</details>

<a id="inverse"></a>
<details>
<summary><strong>🔄 Inverse Video-to-Code, Visual Programming & Vector Foundations (36)</strong></summary>

<table style="width: 100%;">
  <colgroup>
    <col>
    <col style="width: auto;">
    <col style="width: auto;">
  </colgroup>
  <thead>
    <tr>
      <th>Paper</th>
      <th>Domain &amp; Tags</th>
      <th>Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning</strong><br><sub>Qize Yu, Hanzhen Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.40817">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models</strong><br><sub>Dezhi Luo, Fengyuan Yu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.34813">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Rethinking Visual Provenance: Detection and Watermarking Across Direct Visual Generation and LLM-Driven Code Rendering</strong><br><sub>Zheng Gao, Xiaoyu Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.08137">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VizPilot: Automated Onboarding for SVG-based Composite Visualizations using Multimodal LLMs</strong><br><sub>Nishaanthini Gnanavel &amp; Yong Wang</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.27938">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MentalThink: Shaping Thoughts in Mental SVG World</strong><br><sub>Kangheng Lin, Jisheng Yin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.03530">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>GenClaw: Code-Driven Agentic Image Generation</strong><br><sub>Junyan Ye, Jun He et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.30248">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>LiveSVG: Zero-Shot SVG Animation via Video Generation</strong><br><sub>Matan Levy, Ran Margolin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.30174">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Render-in-the-Loop: Vector Graphics Generation via Visual Self-Feedback</strong><br><sub>Guotao Liang, Zhangcheng Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2604.20730">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Structural Evaluation Metrics for SVG Generation via Leave-One-Out Analysis</strong><br><sub>Haonan Zhu, Adrienne Deganutti et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2604.08809">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.02-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VectorGym: A Multi-Task Benchmark for SVG Code Generation, Sketching and Editing</strong><br><sub>Joan Rodriguez, Haotian Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.29852">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Semantic Document Derendering: SVG Reconstruction via Vision-Language Modeling</strong><br><sub>Adam Hazimeh, Ke Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.13478">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VCode: a Multimodal Coding Benchmark with SVG as Symbolic Visual Representation</strong><br><sub>Kevin Qinghong Lin, Yuhao Zheng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.02778">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>JanusCoder: Towards a Foundational Visual-Programmatic Interface for Code Intelligence</strong><br><sub>Qiushi Sun, Jingyang Gong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2510.23538">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SVGThinker: Instruction-Aligned and Reasoning-Driven Text-to-SVG Generation</strong><br><sub>Hanqi Chen, Zhongyin Zhao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2509.24299">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.08-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>UniSVG: A Unified Dataset for Vector Graphic Understanding and Generation with Multimodal Large Language Models</strong><br><sub>Jinke Li, Jiarui Yu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2508.07766">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SVGenius: Benchmarking LLMs in SVG Understanding, Editing and Generation</strong><br><sub>Siqi Chen, Xinyu Dong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2506.03139">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>OmniSVG: A Unified Scalable Vector Graphics Generation Model</strong><br><sub>Yiying Yang, Wei Cheng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2504.06263">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ACL-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ChartCoder: Advancing Multimodal Large Language Model for Chart-to-Code Generation</strong><br><sub>Xuanle Zhao, Xianzhen Luo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2501.06598">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FlipSketch: Flipping Static Drawings to Text-Guided Sketch Animations</strong><br><sub>Hmrishav Bandyopadhyay &amp; Yi-Zhe Song</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2411.10818">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/NeurIPS-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Web2Code: A Large-scale Webpage-to-Code Dataset and Evaluation Framework for Multimodal LLMs</strong><br><sub>Sukmin Yun, Haokun Lin et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2406.20098">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICLR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ChartMimic: Evaluating LMM&#x27;s Cross-Modal Reasoning Capability via Chart-to-Code Generation</strong><br><sub>Cheng Yang, Chufan Shi et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2406.09961">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PosterLLaVa: Constructing a Unified Multi-modal Layout Generator with LLM</strong><br><sub>Tao Yang, Yingmin Luo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2406.02884">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/NeurIPS-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ</strong><br><sub>Jonas Belouadi, Simone Paolo Ponzetto et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2405.15306">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/NAACL-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Plot2Code: A Comprehensive Benchmark for Evaluating Multi-modal Large Language Models in Code Generation from Scientific Plots</strong><br><sub>Chengyue Wu, Yixiao Ge et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2405.07990">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Exploring the Capability of LLMs in Performing Low-Level Visual Analytic Tasks on SVG Data Visualizations</strong><br><sub>Zhongzheng Xu &amp; Emily Wall</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2404.19097">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SVGEditBench: A Benchmark Dataset for Quantitative Assessment of LLM&#x27;s SVG Editing Capabilities</strong><br><sub>Kunato Nishina &amp; Yusuke Matsui</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2404.13710">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/SIGGRAPH%20Asia-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AniClipart: Clipart Animation with Text-to-Video Priors</strong><br><sub>Ronghuan Wu, Wanchao Su et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2404.12347">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/NAACL-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Design2Code: Benchmarking Multimodal Code Generation for Automated Front-End Engineering</strong><br><sub>Chenglei Si, Yanzhe Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2403.03163">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>StarVector: Generating Scalable Vector Graphics Code from Images and Text</strong><br><sub>Juan A. Rodriguez, Abhay Puri et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2312.11556">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/SIGGRAPH-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Breathing Life Into Sketches Using Text-to-Video Priors</strong><br><sub>Rinon Gal, Yael Vinker et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2311.13608">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/NeurIPS-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>LayoutGPT: Compositional Visual Planning and Generation with Large Language Models</strong><br><sub>Weixi Feng, Wanrong Zhu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2305.15393">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/SIGGRAPH%20Asia-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>IconShop: Text-Guided Vector Icon Synthesis with Autoregressive Transformers</strong><br><sub>Ronghuan Wu, Wanchao Su et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2304.14400">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>ViperGPT: Visual Inference via Python Execution for Reasoning</strong><br><sub>Dídac Surís, Sachit Menon et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2303.08128">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Visual Programming: Compositional visual reasoning without training</strong><br><sub>Tanmay Gupta &amp; Aniruddha Kembhavi</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2211.11559">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/SIGGRAPH-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2022-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CLIPasso: Semantically-Aware Object Sketching</strong><br><sub>Yael Vinker, Ehsan Pajouheshgar et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2202.05822">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/SIGGRAPH%20Asia-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2020-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Differentiable Vector Graphics Rasterization for Editing and Learning</strong></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Inverse--Visual--Code-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://people.csail.mit.edu/tzumao/diffvg/">Paper</a></td>
    </tr>
  </tbody>
</table>

</details>

<a id="agents-rl"></a>
<details>
<summary><strong>⚙️ Agent Harnesses, Render-Verified RL (GRPO) & Runtime Systems (36)</strong></summary>

<table style="width: 100%;">
  <colgroup>
    <col>
    <col style="width: auto;">
    <col style="width: auto;">
  </colgroup>
  <thead>
    <tr>
      <th>Paper</th>
      <th>Domain &amp; Tags</th>
      <th>Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>EcoVid: Efficient Code to Video with a Token-Saving and Geometry-Aware Agent Harness</strong><br><sub>Zexuan Yan, Zhikai Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.40472">Paper</a><br><a href="https://github.com/yuriYanZeXuan/EcoVid">Code</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference</strong><br><sub>Wenxiao Wu, Yukang Feng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Hybrid%20Proxy-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.37574">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning</strong><br><sub>Yanzhe Hu, Xiang Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.36916">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions</strong><br><sub>Ahmed Hatem, Caoliwen Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.34730">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Get the Next Moment Right: Short-Term Event Planning for Physically Plausible Video Generation</strong><br><sub>Hao Liu, Xiang Tang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.32337">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>What One Sample Cannot See: Why Fewer Denoising Steps Can Score Higher on Physics Benchmarks</strong><br><sub>Yutao Li &amp; Chen Wang</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.25632">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>EVA-RSI: Recursive Self-Improvement of Video Evaluators for Judging Temporal Quality</strong><br><sub>Yu Yuan, Ruizhou Ding et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.23890">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>⭐ CodeReel: Accelerating Code-to-Video Agents with Exact Frame Reuse and Blocking-Aware Scheduling</strong><br><sub>Junyi Shen &amp; Yao Lu</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.22967">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>K2V: Generative Keyframing For Physically Plausible Video Generation</strong><br><sub>Felix O&#x27;Mahony, Daniel Olmeda Reino et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.17324">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysLoop: Harnessing LLMs&#x27; Physics Awareness for Self-Improving Video Generation Models</strong><br><sub>Yuxuan Chen, Xiaojie Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.16748">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MotionCore: A Latent Neural Simulator for Video Generation with Rigid-Body Dynamics</strong><br><sub>Zheng Wang, Zhengwei Gong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.08904">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Seeing the Unseen: Unified Visible--Invisible Motion for Physically Consistent Video Generation</strong><br><sub>Mingyang Bao, Fangda Ye et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2611.00293">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Risk Decomposition for Hallucination-Aware Video Sampling</strong><br><sub>Chenyan Zheng, Fan Wu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.26069">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>World Models Need a Physical Registry: Learning Internal Predictive States for Physically Plausible World Models</strong><br><sub>Shinseong Kim, Jaeseok Jeong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.16365">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>STRIKE: Learning Visual State Transitions for Physical World Modeling</strong><br><sub>Wenbin Teng, Tianshuo Xu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.09514">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>RULER: Instance-aware Rubric Rewards for SVG Generation</strong><br><sub>Hangyu Ran, Yuhao Zheng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.25270">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.09-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Physically Plausible Video Generation via Visual-Semantic Chain-of-Events Conditioning</strong><br><sub>Zixuan Wang, Yixin Hu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2609.00656">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.08-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>SCOPE: Score-Isolated Agentic Optimization for Video World Models</strong><br><sub>Yuhua Jiang, Jiaming Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Agent%20%2F%20Systems-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2608.15043">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>RefineSVG: Visual Feedback-Driven Reinforcement Learning for Image-to-SVG Generation</strong><br><sub>Shaobo Liu, Feiqiao Mao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.27699">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Visko Orbis 1.0: A Live Model for Real-Time Interactive Long Video Generation</strong><br><sub>Xiangbo Gao, Siyuan Yang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.26694">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>LightCrafter: PBR-Conditioned Video Diffusion Refinement for Controllable and Consistent Relighting</strong><br><sub>Zixin Guo, Yehonathan Litman et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2607.08016">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysisForcing: Physics Reinforced World Simulator for Robotic Manipulation</strong><br><sub>Peiwen Zhang, Yufan Deng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2606.28128">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Proprio: Latent Self-Scoring and Inference-Time Refinement for Physically Plausible Video Generation</strong><br><sub>Mariam Hassan, Kaouther Messaoud et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.28230">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhyMotion: Structured 3D Motion Reward for Physics-Grounded Human Video Generation</strong><br><sub>Yidong Huang, Zun Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2605.14269">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhyCo: Learning Controllable Physical Priors for Generative Motion</strong><br><sub>Sriram Narayanan, Ziyu Jiang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2604.28169">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Self-Consistency for LLM-Based Motion Trajectory Generation and Verification</strong><br><sub>Jiaju Ma, R. Kenny Jones et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.29301">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Reliable Reasoning in SVG-LLMs via Multi-Task Multi-Reward Reinforcement Learning</strong><br><sub>Haomin Wang, Qi Wei et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.16189">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.01-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysRVG: Physics-Aware Unified Reinforcement Learning for Video Generative Models</strong><br><sub>Qiyuan Zhang, Biao Gong et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2601.11087">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Bootstrapping Physics-Grounded Video Generation through VLM-Guided Iterative Self-Refinement</strong><br><sub>Yang Liu, Xilin Zhao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.20280">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PhysCorr: Dual-Reward DPO for Physics-Constrained Text-to-Video Generation with Automated Preference Selection</strong><br><sub>Peiyao Wang, Weining Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.03997">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Improving the Physics of Video Generation with VJEPA-2 Reward Signal</strong><br><sub>Jianhao Yuan, Xiaofeng Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2510.21840">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Reason-SVG: Enhancing Structured Reasoning for Vector Graphics Generation with Reinforcement Learning</strong><br><sub>Ximing Xing, Ziteng Xue et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2505.24499">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Rendering-Aware Reinforcement Learning for Vector Graphics Generation</strong><br><sub>Juan A. Rodriguez, Haotian Zhang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/SVG%20%2F%20Lottie-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2505.20793">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.01-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning</strong><br><sub>DeepSeek-AI, Daya Guo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2501.12948">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.02-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models</strong><br><sub>Zhihong Shao, Peiyi Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2402.03300">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2017.07-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Proximal Policy Optimization Algorithms</strong><br><sub>John Schulman, Filip Wolski et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Agents--RL--Systems-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/1707.06347">Paper</a></td>
    </tr>
  </tbody>
</table>

</details>

<a id="foundations"></a>
<details>
<summary><strong>🎞️ Pixel Video Diffusion, Controllable Video & Foundational Engines (39)</strong></summary>

<table style="width: 100%;">
  <colgroup>
    <col>
    <col style="width: auto;">
    <col style="width: auto;">
  </colgroup>
  <thead>
    <tr>
      <th>Paper</th>
      <th>Domain &amp; Tags</th>
      <th>Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>GeoFlip Preview: Benchmarking Geometry-Sensitive Physics in Video Generation</strong><br><sub>Yuqi Li, Junming Liu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2610.42002">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.06-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Physics-IQ Verified</strong><br><sub>Tim Rädsch, Yuki M Asano et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2606.18943">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2026.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Video Generation Models as World Models: Efficient Paradigms, Architectures and Algorithms</strong><br><sub>Muyang He, Hanzhong Guo et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2603.28489">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Simulating the Visual World with Artificial Intelligence: A Roadmap</strong><br><sub>Jingtong Yue, Ziqi Huang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Survey%20%2F%20Review-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2511.08585">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.05-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Force Prompting: Video Generation Models Can Learn and Generalize Physics-based Control Signals</strong><br><sub>Nate Gillman, Charles Herrmann et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2505.19386">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Uni3C: Unifying Precisely 3D-Enhanced Camera and Human Motion Controls for Video Generation</strong><br><sub>Chenjie Cao, Jingkai Zhou et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2504.14899">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>WorldScore: A Unified Evaluation Benchmark for World Generation</strong><br><sub>Haoyi Duan, Hong-Xing Yu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2504.00983">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Exploring the Evolution of Physics Cognition in Video Generation: A Survey</strong><br><sub>Minghui Lin, Xiang Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Survey%20%2F%20Review-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2503.21765">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VBench-2.0: Advancing Video Generation Benchmark Suite for Intrinsic Faithfulness</strong><br><sub>Dian Zheng, Ziqi Huang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2503.21755">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Wan: Open and Advanced Large-Scale Video Generative Models</strong><br><sub>Team Wan, Ang Wang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2503.20314">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICML-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>PISA Experiments: Exploring Physics Post-Training for Video Diffusion Models by Watching Stuff Drop</strong><br><sub>Chenyu Li, Oscar Michel et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/RL%20%2F%20Post--Training-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2503.09595">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025.03-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>WISA: World Simulator Assistant for Physics-Aware Text-to-Video Generation</strong><br><sub>Jing Wang, Ao Ma et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2503.08153">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VACE: All-in-One Video Creation and Editing</strong><br><sub>Zeyinzi Jiang, Zhen Han et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Inverse%20%2F%20Editing-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2503.07598">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Do generative video models understand physical principles?</strong><br><sub>Saman Motamed, Laura Culp et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2501.09038">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Engine-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Three.js: JavaScript 3D Library</strong><br><sub>Ricardo Cabello &amp; Three.js Contributors</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://threejs.org/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Engine-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Remotion: Make Videos Programmatically Using React</strong><br><sub>Remotion Developers</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Web%20%2F%20Data-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://www.remotion.dev/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Engine-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Manim – Mathematical Animation Framework</strong><br><sub>The Manim Community Developers</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://www.manim.community/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Engine-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>FFmpeg Multimedia Framework</strong><br><sub>FFmpeg Developers</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://ffmpeg.org/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Engine-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Blender – A 3D Modelling and Rendering Package</strong><br><sub>Blender Online Community</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/3D%20%2F%20Engine-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://www.blender.org/">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.12-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>HunyuanVideo: A Systematic Framework For Large Video Generative Models</strong><br><sub>Weijie Kong, Qi Tian et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2412.03603">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>How Far is Video Generation from World Model: A Physical Law Perspective</strong><br><sub>Bingyi Kang, Yang Yue et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Code%20World%20Model-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2411.02385">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Movie Gen: A Cast of Media Foundation Models</strong><br><sub>Adam Polyak, Amit Zohar et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2410.13720">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.10-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Towards World Simulator: Crafting Physical Commonsense-Based Benchmark for Video Generation</strong><br><sub>Fanqing Meng, Jiaqi Liao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"><br><img src="https://img.shields.io/badge/Physics-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2410.05363">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICLR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CogVideoX: Text-to-Video Diffusion Models with An Expert Transformer</strong><br><sub>Zhuoyi Yang, Jiayan Teng et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2408.06072">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024.04-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MagicTime: Time-lapse Video Generation Models as Metamorphic Simulators</strong><br><sub>Shenghai Yuan, Jinfa Huang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2404.05014">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICLR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2025-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>CameraCtrl: Enabling Camera Control for Text-to-Video Generation</strong><br><sub>Hao He, Yinghao Xu et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2404.02101">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ECCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>DragAnything: Motion Control for Anything using Entity Representation</strong><br><sub>Weijia Wu, Zhuang Li et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2403.07420">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Tech%20Report-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Video Generation Models as World Simulators</strong><br><sub>Tim Brooks, Bill Peebles et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://openai.com/research/video-generation-models-as-world-simulators">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/SIGGRAPH-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>MotionCtrl: A Unified and Flexible Motion Controller for Video Generation</strong><br><sub>Zhouxia Wang, Ziyang Yuan et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2312.03641">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/CVPR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>VBench: Comprehensive Benchmark Suite for Video Generative Models</strong><br><sub>Ziqi Huang, Yinan He et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"><br><img src="https://img.shields.io/badge/Benchmark-green" alt="Tag" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2311.17982">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/arXiv-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023.11-red" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Stable Video Diffusion: Scaling Latent Video Diffusion Models to Large Datasets</strong><br><sub>Andreas Blattmann, Tim Dockhorn et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2311.15127">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICLR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2024-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>AnimateDiff: Animate Your Personalized Text-to-Image Diffusion Models without Specific Tuning</strong><br><sub>Yuwei Guo, Ceyuan Yang et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2307.04725">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Adding Conditional Control to Text-to-Image Diffusion Models</strong><br><sub>Lvmin Zhang, Anyi Rao et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2302.05543">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICCV-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Scalable Diffusion Models with Transformers</strong><br><sub>William Peebles &amp; Saining Xie</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2212.09748">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICLR-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2023-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Make-A-Video: Text-to-Video Generation without Text-Video Data</strong><br><sub>Uriel Singer, Adam Polyak et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2209.14792">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/NeurIPS-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2022-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Video Diffusion Models</strong><br><sub>Jonathan Ho, Tim Salimans et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2204.03458">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/ICML-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2021-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Learning Transferable Visual Models From Natural Language Supervision</strong><br><sub>Alec Radford, Jong Wook Kim et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/2103.00020">Paper</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/Engine-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2020-teal" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>3Blue1Brown: Animation Engine for Explanatory Math Videos</strong><br><sub>Grant Sanderson</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://github.com/3b1b/manim">Project</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/NeurIPS-555555" alt="Venue" style="display: inline-block; vertical-align: middle;"><img src="https://img.shields.io/badge/2017-blue" alt="Time" style="display: inline-block; vertical-align: middle; margin-left: -3px;"><br><strong>Attention Is All You Need</strong><br><sub>Ashish Vaswani, Noam Shazeer et al.</sub></td>
      <td style="white-space: nowrap;"><img src="https://img.shields.io/badge/Foundations--Engines-purple" alt="Domain" height="20"></td>
      <td style="white-space: nowrap;"><a href="https://arxiv.org/abs/1706.03762">Paper</a></td>
    </tr>
  </tbody>
</table>

</details>

### Datasets, Benchmarks & Substrates

Evaluating code-to-video generation spans **four complementary verification dimensions**: **T1** Execution &amp; Budgets, **T2** Visual &amp; Motion Fidelity, **T3** Rubrics &amp; Deterministic Verifiers, and **T4** Knowledge Recovery. Only **1 of 26** primary benchmarks (*MotionGraphicsBench*; 2/26 if counting *EditLoop*'s bit-exact render-cache regression check) implements behavioral programmatic verification.

<div align="center">
  <img src="images/benchmarks.png" alt="Four-Dimensional Verification Matrix Across 26 Benchmarks" width="96%"/>
</div>

<details open>
<summary><strong>📊 Benchmarks (26 Primary Code-to-Video Benchmarks)</strong></summary>

| Domain | Benchmark | Scale &amp; Scope | Modality | Stack | T1 | T2 | T3 | T4 | Key Empirical Finding |
|--------|-----------|-------------------|----------|-------|:--:|:--:|:--:|:--:|-----------------------|
| **STEM & Education** | [TheoremExplainBench (2025)](https://arxiv.org/abs/2502.19400) | 240 STEM theorems | T2V | Manim | ✅ | ✅ | ✅ | ⬜ | N=5 repair hits 93.8% RSR; layout flaws persist |
| **STEM & Education** | [MMMC / TeachQuiz (2025/26)](https://arxiv.org/abs/2510.01174) | 117 3B1B / 456 units | T2V | Manim | ✅ | ⬜ | ✅ | ✅ | Code2Video +40% vs. direct code; TeachQuiz recovery |
| **STEM & Education** | [VisualEDU (2025)](https://aclanthology.org/2025.findings-emnlp.887/) | Math problem solving | T2V | Manim | ✅ | ✅ | ✅ | ⬜ | Top VLM 64.9% overall; &lt;56% on hard tasks |
| **STEM & Education** | [ManimBench (2026)](https://arxiv.org/abs/2604.18364) | Render-verified scenes | T2V | Manim | ✅ | ✅ | ⬜ | ⬜ | Open 30B GRPO+RITL beats GPT-4.1; 4B hits 97% RSR |
| **STEM & Education** | [EduVideoBench (2026)](https://arxiv.org/abs/2605.26918) | Balanced classroom ed. | T2V | Any | ⬜ | ⬜ | ✅ | ✅ | Single notation/pacing error invalidates KSA validity |
| **Web, Vector & Data** | [SVGAnim-134k (2026)](https://arxiv.org/abs/2605.01517) | 134k vector anims | T2V/SVG | SVG DOM | ✅ | ✅ | ⬜ | ⬜ | SSU+GRPO hits 100% RSR vs. 86–89% frontier LLMs |
| **Web, Vector & Data** | [LottieBench (2026)](https://arxiv.org/abs/2604.11792) | 660k train / Lottie | T2V/I2V | Lottie JSON | ✅ | ✅ | ⬜ | ⬜ | Prior SDS SVG animators fail complex Lottie trees |
| **Web, Vector & Data** | [MotionGraphicsBench (2026)](https://arxiv.org/abs/2611.10592) | 100 Lottie-SVG edits | I2V | SVG / JS | ✅ | ⬜ | ✅ | ⬜ | **Deterministic verifiers**: 93.3% human agreement (+4.4–12.8% vs. VLM) |
| **Web, Vector & Data** | [DataReel (2026)](https://arxiv.org/abs/2604.25220) | 328 real data videos | Tab+I+T | Web / Chart | ✅ | ✅ | ✅ | ⬜ | Open VLMs fail &le;39.8%; static charts &amp; sync drift |
| **Web, Vector & Data** | [Code2Video-Compass (2026)](https://arxiv.org/abs/2610.28416) | 2,104 tasks (10 cat.) | T/I/V2V | Remotion | ✅ | ✅ | ✅ | ⬜ | All 15 MLLMs degrade with state-dependency depth |
| **Web, Vector & Data** | [VibeVideoBench (2026)](https://arxiv.org/abs/2610.35864) | 239 EN/ZH (12 cat.) | T2V | Sandbox | ✅ | ⬜ | ✅ | ⬜ | 13k rubrics; 76.3% core pass; 75% lost = timeouts |
| **Web, Vector & Data** | [Animation2Code (2026)](https://arxiv.org/abs/2606.28593) | 1,069 web animations | V2Code | HTML/JS | ✅ | ✅ | ⬜ | ⬜ | Exposes steep gap between static &amp; dynamic coding |
| **Web, Vector & Data** | [ReelCodeBench (2026)](https://arxiv.org/abs/2611.36565) | Rebuild + edit reels | V2V | Web/Three | ✅ | ✅ | ✅ | ⬜ | Tests whether LLMs can edit code they rebuilt |
| **Web, Vector & Data** | [CodingVBench (2026)](https://arxiv.org/abs/2611.36927) | Code vs. pixel video | T2V | Multi-code | ✅ | ✅ | ✅ | ⬜ | Shows pixel-validated VBench action scores fail on code |
| **Web, Vector & Data** | [StudioBench (2026)](https://arxiv.org/abs/2611.28902) | Productive AV creation | T2V | Multi-stage | ✅ | ✅ | ✅ | ⬜ | End-to-end MLLM visuals, sound &amp; editing evaluation |
| **3D & Physics** | [BlenderGym (2025)](https://arxiv.org/abs/2504.01786) | 245 start–goal scenes | I2Code | Blender | ✅ | ✅ | ⬜ | ⬜ | Verifier inference scaling rivals generator scaling |
| **3D & Physics** | [MoReSet (2025)](https://arxiv.org/abs/2512.04221) | 1,275 Newtonian clips | T2V | Physics sim | ⬜ | ✅ | ⬜ | ⬜ | SOTA pixel T2V fails Newtonian trajectory validity |
| **3D & Physics** | [VisPhyBench (2026)](https://arxiv.org/abs/2602.13294) | 209 scenes / 108 templ. | V2Code | Three/p5 | ✅ | ✅ | ⬜ | ⬜ | 97.7% valid renders; weak physical constant inference |
| **3D & Physics** | [VibePrevisBench (2026)](https://arxiv.org/abs/2611.15789) | 4D multi-shot scenes | T2V | Blender | ✅ | ✅ | ✅ | ⬜ | Audits 4D camera, layout, and multi-shot coding |
| **3D & Physics** | [BVB (2026)](https://arxiv.org/abs/2609.15478) | Real-video rebuild (51 cfg) | V2Code | Blender | ✅ | ✅ | ⬜ | ⬜ | 88.6 Latent Sim. yet only **53.7%** Dual-VQA fact retention |
| **3D & Physics** | [CineRecon (2026)](https://arxiv.org/abs/2610.16577) | 50 videos / 360 clips | V2Code | Blender | ✅ | ✅ | ✅ | ⬜ | Proxy/Simplified/Detailed tiers expose motion/contact gaps |
| **Hybrid, Worlds & Runtime** | [CodeVideoBench (2026)](https://code-video-model.github.io/) | 22 cases (8 apps) | Proxy+I | Three+VDM | ⬜ | ✅ | ✅ | ⬜ | Early-Step Cond. beats VACE by +5 to +11 points |
| **Hybrid, Worlds & Runtime** | [ProxyGenBench (2026)](https://arxiv.org/abs/2611.34457) | Proxy-guided video | Proxy+T | 3D+VDM | ⬜ | ✅ | ✅ | ⬜ | Separates Preserve, Complete, and Ignore-artifact axes |
| **Hybrid, Worlds & Runtime** | [PROWBench (2026)](https://arxiv.org/abs/2610.02205) | Programmed events | Code+Prx | Prog. WM | ⬜ | ✅ | ✅ | ⬜ | Tests fidelity to fine-grained program state rules |
| **Hybrid, Worlds & Runtime** | [Paper2Video (2025)](https://arxiv.org/abs/2510.05096) | 101 papers + talks | Doc2Vid | Slides+TTS | ⬜ | ✅ | ⬜ | ✅ | PresentQuiz &amp; IP Memory; PaperTalker leads |
| **Hybrid, Worlds & Runtime** | [EditLoop (2026)](https://arxiv.org/abs/2611.22967) | Replayable builds | Trace | CLI | ✅ | ⬜ | ⬜ | ⬜ | CodeReel saves 36.3–57.9% wait (bit-exact cache check) |

</details>

<details>
<summary><strong>🛠️ Executable Rendering Substrates &amp; DSLs (9 Major Stacks)</strong></summary>

Legend: 🟢 Strong / Fast · ◐ Moderate / Optional · ⚪ Absent / Heavy

| Substrate / DSL | Primary Visual Domain | Physics | A/V Clock | LLM Prior | Speed | Token Eff. | Representative Systems |
|-----------------|-----------------------|:-------:|:---------:|:---------:|:-----:|:----------:|------------------------|
| [Manim (CE / GL)](https://www.manim.community/) | STEM theorems, equations, algorithm tutorials | ⚪ | ◐ | ⚪ | ◐ | ◐ | TEA, Code2Video, ManimCode, ALGOGEN |
| [SVG DOM / CSS / SSU](https://developer.mozilla.org/en-US/docs/Web/SVG) | Vector icons, diagrams, UI motion | ⚪ | ⚪ | 🟢 | 🟢 | 🟢 | Keyframer, Decomate, VAnim, MotionGraphicsBench |
| [Lottie JSON (Tokenized)](https://lottiefiles.com/) | Production UI/web vector animation | ⚪ | ⚪ | ◐ | 🟢 | 🟢 | OmniLottie, LottieGPT |
| [HTML/Canvas + Remotion](https://www.remotion.dev/) | General motion graphics, data stories, explainers | ◐ | 🟢 | 🟢 | ◐ | ◐ | Code2Video-Compass, VibeVideoBench, DataReel |
| [GLSL / p5.js / Cairo](https://p5js.org/) | Audio-reactive shaders, plots, 2D physics | ◐ | 🟢 | 🟢 | 🟢 | 🟢 | AI Co-Artist, VisPhyWorld, VibeVideoBench |
| [Three.js / WebGL](https://threejs.org/) | Fast 3D previs (&lt;1 min), rigid-body worlds | 🟢 | ◐ | 🟢 | 🟢 | 🟢 | Code Video Model, VisPhyWorld, Compass |
| [Blender Python (`bpy`)](https://www.blender.org/) | 3D CGI, 4D blockouts, multi-physics proxies | 🟢 | ◐ | ◐ | ⚪ | ⚪ | GPT4Motion, Kubrick, Video-Coder, Coda-DaVinci |
| [Unity / Unreal Engine](https://www.unrealengine.com/) | Multi-shot 3D film, persistent virtual worlds | 🟢 | 🟢 | ⚪ | ◐ | ⚪ | FilmAgent, CineU |
| [LaTeX/PPTX + FFmpeg](https://ffmpeg.org/) | Academic paper talks, doc-to-video, NLE edits | ⚪ | 🟢 | 🟢 | 🟢 | 🟢 | Paper2Video, PresentAgent-2, CutClaw |

</details>

## 📖 Citation

If you find this survey or repository useful in your research, please cite our paper:

```bibtex
@article{tang2026code2video,
  title={Code-to-Video Generation: Paradigms, Agents, Systems, and Evaluation},
  author={Tang, Jiaqi and Hu, Jiahao and Gu, Zheyuan and Xu, Xiaogang and Wang, Shu and Ma, Ke and Zhou, Jingqi and Liu, Luping and Zhao, Jiaxi and Ping, Bowen and Niu, Jiaxin and Zhang, Simeng and Han, Xiaotian and Zhang, Xiao and Wu, Jiafei and Zhou, Lu and Liu, Zhe and Huang, Xinyi and Wei, Wei and Xiao, Fu and Yin, Jianwei and Chen, Ying-Cong and Zhang, Zhenyu and Chen, Qifeng},
  year={2026},
  url={https://github.com/jqtangust/Awesome-Code2Video}
}
```

## 🤝 How to Contribute

We warmly welcome community contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines, or use our [Add Paper / Benchmark Issue Form](https://github.com/jqtangust/Awesome-Code2Video/issues/new?template=add_paper.yml) / open a [Pull Request](https://github.com/jqtangust/Awesome-Code2Video/pulls).

## 📄 License

The curated list and associated resources in this repository are licensed under [CC BY-NC 4.0](LICENSE). You are free to share and adapt the material for non-commercial purposes with appropriate attribution.

The survey paper (`paper/`) is **All Rights Reserved** — copyright belongs to the authors. You may read and cite the paper, but redistribution or modification of the paper itself is not permitted without explicit written permission.

## ✨ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=jqtangust/Awesome-Code2Video&type=date&legend=top-left)](https://www.star-history.com/#jqtangust/Awesome-Code2Video&type=date&legend=top-left)

## ✉️ Contact

If you have any questions, suggestions, or would like to collaborate, feel free to reach out:

- **Jiaqi Tang** (Project Leader, HKUST): [jtang092@connect.ust.hk](mailto:jtang092@connect.ust.hk)
- **Jiahao Hu** (Project Leader, Baidu ERNIE Team): [GitHub](https://github.com/591582523h) · [Google Scholar](https://scholar.google.com/citations?user=ZjD0qzMAAAAJ)
- **Zhenyu Zhang** (Corresponding Author, Baidu ERNIE Team): [zhangzhenyu07@baidu.com](mailto:zhangzhenyu07@baidu.com)
- **Qifeng Chen** (Corresponding Author, HKUST): [cqf@ust.hk](mailto:cqf@ust.hk)

<div align="right"><a href="#-awesome-code2video"><strong>⬆ Back to top</strong></a></div>
