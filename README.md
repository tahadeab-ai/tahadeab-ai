<div align="center">

# Taha Dhiab

**IT Student & AI Engineer**  
LLMs & Fine-Tuning (GRPO/RLVR · QLoRA · GGUF) · AI Agents & MCP · Vision-Language Models · On-Device Edge AI · Full-Stack AI Systems

Final-year Information Technology student at Thamar University — building reproducible, local-first AI models, agent evaluation harnesses, and edge systems (**5,945+ downloads on Hugging Face** as of Dec 2026).

<p>
  <a href="https://huggingface.co/tahadhiab">
    <img src="https://img.shields.io/badge/Hugging_Face-tahadhiab-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000000" alt="Hugging Face" />
  </a>
  <a href="https://www.linkedin.com/in/taha-dhiab">
    <img src="https://img.shields.io/badge/LinkedIn-Taha_Dhiab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://www.kaggle.com/tahadhiab">
    <img src="https://img.shields.io/badge/Kaggle-tahadhiab-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" />
  </a>
  <a href="mailto:tahadeab60@gmail.com">
    <img src="https://img.shields.io/badge/Email-tahadeab60%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

</div>

---

### Start Here (60 Seconds)

1. **Arabic Reasoning LLM:** [**ara-reason-grpo**](https://github.com/tahadeab-ai/ara-reason-grpo) — Qwen3-1.7B fine-tuned via SFT + Language-Gated GRPO for Arabic mathematical reasoning (`53.06%` math accuracy (GRPO-Only), `98.61%` Arabic purity (SFT+GRPO), `1.11 GB` GGUF).
2. **Arabic Document VLM & SDK:** [**aradegdoc-bench**](https://github.com/tahadeab-ai/aradegdoc-bench) + [**aradockit**](https://github.com/tahadeab-ai/aradockit) ([PyPI](https://pypi.org/project/aradockit/)) — abstention-calibrated degraded Arabic document extraction benchmark & offline-first Python SDK.
3. **Offline On-Device Android AI:** [**silent-exec**](https://github.com/tahadeab-ai/silent-exec) & [**aravision-ai**](https://github.com/tahadeab-ai/aravision-ai) — local edge agents, GGUF inference, and real-time computer vision on Android.

---

### Flagship Projects

| Project | Domain | Key Highlight | Live Demo / Release |
| :--- | :--- | :--- | :--- |
| [**ara-reason-grpo**](https://github.com/tahadeab-ai/ara-reason-grpo) | LLM Fine-Tuning & RLVR | Qwen3-1.7B fine-tuned via SFT + Language-Gated GRPO on Arabic-GSM8K (**53.06% math accuracy** (GRPO-Only), **98.61% Arabic purity** (SFT+GRPO), 1.11 GB GGUF, **1,000+ HF downloads**) | [HF Space](https://huggingface.co/spaces/tahadhiab/ara-reason-qwen3-1.7b-demo) · [HF Model](https://huggingface.co/tahadhiab/ara-reason-qwen3-1.7b-grpo) · [v1.1.0](https://github.com/tahadeab-ai/ara-reason-grpo/releases) |
| [**aradegdoc-bench**](https://github.com/tahadeab-ai/aradegdoc-bench) | Document VLM & Benchmark | Abstention-calibrated degraded Arabic document JSON extraction benchmark & fine-tuned 2B VLM | [HF Space](https://huggingface.co/spaces/tahadhiab/aradegdoc-demo) · [HF GGUF](https://huggingface.co/tahadhiab/aradegdoc-vlm-gguf) · [v2.1.1](https://github.com/tahadeab-ai/aradegdoc-bench/releases/tag/v2.1.1) · **30.9x lower hallucination (v2.0.1 OE)** · [AraDocKit](https://github.com/tahadeab-ai/aradockit) (`pip install aradockit` + `15.53 MiB` bilingual Android APK) · `1,407+` GGUF downloads |
| [**mcp-eval-harness**](https://github.com/tahadeab-ai/mcp-eval-harness) | AI Agents & MCP Security | Bilingual (AR/EN), local-first evaluation framework for MCP tool calling, agent reliability, security, and regression benchmarking | [v0.2.0](https://github.com/tahadeab-ai/mcp-eval-harness/releases/tag/v0.2.0) |
| [**silent-exec**](https://github.com/tahadeab-ai/silent-exec) | On-Device AI Agent | Offline-first Android AI agent powered by `llama.cpp` (GGUF), Accessibility/Shizuku automation, and Jetpack Compose | [Releases](https://github.com/tahadeab-ai/silent-exec/releases) |
| [**edge-modelops-registry**](https://github.com/tahadeab-ai/edge-modelops-registry) | ModelOps & OTA Delivery | Centralized OTA model registry (GGUF, NCNN, ONNX) with SHA-256 verification and per-app JSON feeds | [model-v1.0.7](https://github.com/tahadeab-ai/edge-modelops-registry/releases/tag/model-v1.0.7) |
| [**shelf-pulse-ai**](https://github.com/tahadeab-ai/shelf-pulse-ai) | Edge Computer Vision | Experimental offline Android retail shelf-facing counter using YOLO11n, NCNN (Vulkan C++17), ByteTrack-cpp, and Jetpack Compose | [v2.4.0](https://github.com/tahadeab-ai/shelf-pulse-ai/releases) |

Additional work: [**yolo11-vision-studio**](https://github.com/tahadeab-ai/yolo11-vision-studio) (Flutter + NCNN multi-task CV) · [**ai-road-damage-detection**](https://github.com/tahadeab-ai/ai-road-damage-detection) (VeloPath RDD2022) · [**Fullstack_Chat_MCP**](https://github.com/tahadeab-ai/Fullstack_Chat_MCP) (Real-time Full-Stack MCP Chat).

---

### Core Engineering Stack
- **LLMs, Fine-Tuning & Quantization:** PyTorch, QLoRA, SFT, GRPO/RLVR, Unsloth, TRL, Hugging Face, `llama.cpp`, GGUF
- **AI Agents & Evaluation:** Model Context Protocol (MCP), Tool Calling, Agent Reliability & Security Testing, Kaggle GPU & Benchmarks
- **Vision-Language & Edge AI:** VLMs, PaddleOCR, YOLO11, Tencent NCNN (Vulkan/NEON), ONNX, OpenCV, Android NDK (C++17), Kotlin/Compose, Flutter
- **Full-Stack & MLOps:** Python, TypeScript/Next.js, FastAPI, Docker, Prisma, GitHub Actions CI, OTA ModelOps

---

### Full-Stack & Legacy Portfolio

> Looking for my broader software engineering archive? Visit my original GitHub account: [**github.com/tahadeab**](https://github.com/tahadeab) — covering Web, Desktop, C#/C++/PHP, **ERPNext Arabic**, and Automation projects.
