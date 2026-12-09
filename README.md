# Search in Docs

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Llama_2-Local_RAG-FBBC04?style=for-the-badge" alt="Llama 2 Local RAG">
  <img src="https://img.shields.io/badge/Flask-Web_UI-202124?style=for-the-badge&logo=flask&logoColor=white" alt="Flask Web UI">
</p>

**Search in Docs** is a local, privacy-first **document question-answering (RAG) web interface** powered by [Llama 2](https://ai.meta.com/llama/) and LangChain. It runs entirely offline on **CPU, GPU, or hybrid CPU+GPU** hardware.

![Search in Docs Web UI](assets/example.png)

---

## Key Improvements Over Upstream

Built on [Llama-2-Open-Source-LLM-CPU-Inference](https://github.com/kennethleungty/Llama-2-Open-Source-LLM-CPU-Inference) and [this guide](https://towardsdatascience.com/running-llama-2-on-cpu-inference-for-document-q-a-3d636037a3d8), adding:

- **Persistent Flask Web UI:** Ask continuous follow-up questions without reloading the LLM weights on every query.
- **Expandable Source Citations:** Inspect retrieved document chunks and jump directly to the exact PDF page (automatically appends `#page=<page>`).

---

## Architecture

```mermaid
flowchart LR
    A[Local PDF & TXT Docs] --> B[Chunking & Embeddings<br/>db_build.py]
    B --> C[(Local Vector Store)]
    Q[User Question<br/>Flask Web UI / CLI] --> R[Semantic Retrieval]
    C --> R
    R --> L[Quantized Llama 2<br/>CPU / CUDA Inference]
    L --> O[Answer + Expandable<br/>PDF #page Citations]
```

---

## Quickstart

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(For GPU acceleration, install PyTorch with CUDA support.)*

2. **Add your documents:**
   Place your `.pdf` or `.txt` files inside the `data/` directory (replacing the sample `Uruguay - Wikipedia.pdf`).

3. **Download a quantized model into `models/`:**
   Download a GGML/GGUF model from Hugging Face, such as [TheBloke/Llama-2-7B-Chat-GGML](https://huggingface.co/TheBloke/Llama-2-7B-Chat-GGML) (for example, [`llama-2-7b-chat.ggmlv3.q2_K.bin`](https://huggingface.co/TheBloke/Llama-2-7B-Chat-GGML/blob/main/llama-2-7b-chat.ggmlv3.q2_K.bin)).

4. **Configure [`config/config.yml`](config/config.yml):**
   - `MODEL_BIN_PATH`: Path to your downloaded model file.
   - `DEVICE`: `cuda` for GPU or `cpu` for CPU-only inference.
   - `GPU_LAYERS`: Number of model layers offloaded to VRAM (higher is faster; e.g., `30` layers on an RTX `3060Ti`). Lower this value if you hit out-of-memory errors.
   - `MODEL_TYPE`: Model family name if using a non-Llama model.

5. **Build the vector index:**
   ```bash
   python db_build.py
   ```

6. **Run the app:**
   - **CLI mode** (recommended first to verify model loading):
     ```bash
     python endless.py
     ```
   - **Web UI mode** (opens at [http://localhost:5000](http://localhost:5000)):
     ```bash
     flask run
     ```

---

## References

- Upstream CLI project: [kennethleungty/Llama-2-Open-Source-LLM-CPU-Inference](https://github.com/kennethleungty/Llama-2-Open-Source-LLM-CPU-Inference)
