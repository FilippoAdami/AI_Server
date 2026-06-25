# Monday LLM + Embeddings Server

This directory contains the configurations to spin up a sandboxed LLM Inference Server and a CPU-optimized Embeddings Server. The configuration is completely model-agnostic and supports dynamic model swapping and modality toggling via environment variables.

## Features

1. **LLM Server (`llama.cpp`)**:
   - AMD GPU Acceleration via ROCm (`ghcr.io/ggerganov/llama.cpp:server-rocm`).
   - Full GGUF support.
   - Multimodal support (Vision-Language Models / Audio input models) using projector (`mmproj`) files.

2. **Embeddings Server (`text-embeddings-inference`)**:
   - Uses Hugging Face's Rust-based `text-embeddings-inference` (TEI) CPU image.
   - Extremely fast inference (sub-200ms) with native CPU optimizations (ONNX / Candle).
   - Dynamically loads any embedding model ID (e.g. `Qwen/Qwen3-Embedding-0.6B` or `BAAI/bge-m3`).

---

## Setup & Running

1. **Download your GGUF models** and place them inside the `./models` directory (e.g., `./models/llama-3-8b-instruct.Q4_K_M.gguf`).
2. **Create a `.env` file** in this directory to configure your models:
   ```env
   # Ports
   LLM_PORT=8082
   EMBEDDING_PORT=8083

   # Model Selections
   LLM_MODEL_FILE=llama-3-8b-instruct.Q4_K_M.gguf
   LLM_CONTEXT_SIZE=8192
   EMBEDDING_MODEL_ID=Qwen/Qwen3-Embedding-0.6B

   # Toggles & Modalities (e.g. vision/multimodal)
   # To enable multimodal support, download the mmproj file and pass it here:
   EXTRA_ARGS=--mmproj /models/mmproj-model-f16.gguf
   ```
3. Run the services via Docker Compose:
   ```bash
   docker compose up -d
   ```

## Licensing Notice

- **llama.cpp**: Licensed under **MIT**.
- **text-embeddings-inference (TEI)**: Licensed under the **Hugging Face Optimized Inference License (HFOIL)**. It is free for local CPU usage, research, and non-commercial prototyping. Review HFOIL terms if deploying commercially.
