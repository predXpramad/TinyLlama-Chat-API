# 🦙 TinyLlama-1.1B Chat API

A lightweight, high-performance inference API for the **TinyLlama-1.1B-Chat-v1.0** model. This project provides a production-ready wrapper using **FastAPI** and **Transformers**, designed to run efficiently even on systems with limited resources.

[](https://hub.docker.com/r/predxpramad/qwen-api)
[](https://github.com/predXpramad/TinyLlama-Chat-API)
[](https://fastapi.tiangolo.com/)

## 🚀 Overview

[cite_start]This repository contains the source code to deploy a compact yet capable LLM endpoint[cite: 1, 2, 3]. By leveraging the **TinyLlama-1.1B** model, this API offers extremely low latency and a small memory footprint, making it ideal for edge computing or local development.

### ✨ Key Features

  * [cite_start]**FastAPI Integration:** Asynchronous endpoints for fast request handling[cite: 3].
  * **Hardware Adaptive:** Automatically detects CUDA for `float16` precision or falls back to `float32` on CPU.
  * **Optimized Inference:** Uses `device_map="auto"` to manage model placement across available hardware.
  * [cite_start]**Containerized:** Ready-to-use Docker environment based on Python 3.10-slim[cite: 1].
  * **Minimalist Design:** Only 1.1B parameters, allowing for rapid deployment and testing.

-----

## 🛠 Tech Stack

  * **Model:** [TinyLlama/TinyLlama-1.1B-Chat-v1.0](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0)
  * [cite_start]**Framework:** FastAPI & Uvicorn [cite: 3]
  * [cite_start]**Libraries:** PyTorch, Transformers, Accelerate [cite: 3]
  * [cite_start]**Deployment:** Docker (Linux-based slim image) [cite: 1]

-----

## 📦 Getting Started

### Method 1: Running with Docker (Recommended)

You can pull the pre-built image directly from Docker Hub:

```bash
# Pull the latest image
docker pull predxpramad/qwen-api:latest

# Run the container (Map port 8000)
docker run -p 8000:8000 predxpramad/qwen-api
```

### Method 2: Local Installation

1.  **Clone the Repository:**

    ```bash
    git clone https://github.com/predXpramad/TinyLlama-Chat-API.git
    cd TinyLlama-Chat-API
    ```

2.  [cite_start]**Install Dependencies:** [cite: 2, 3]

    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the API:**

    ```bash
    uvicorn app:app --host 0.0.0.0 --port 8000
    ```

-----

## 📡 API Usage

### Endpoint: `POST /chat`

**Request Body:**

```json
{
  "prompt": "Tell me a short joke about coding."
}
```

**Example Curl:**

```bash
curl -X POST "http://localhost:8000/chat" \
     -H "Content-Type: application/json" \
     -d '{"prompt": "How does a computer get drunk?"}'
```

-----

## 🎯 Use Cases

  * **Edge AI:** Deploying smart assistants on low-power devices.
  * **Prototyping:** Rapidly testing LLM integrations without high cloud costs.
  * **Educational Tools:** Learning how to wrap Hugging Face models into production APIs.
  * **Chatbot Backend:** Serving as the inference engine for simple customer support bots.

-----

## 🤝 Contributing

Contributions make the developer community better\! To contribute:

1.  **Fork** the project on GitHub.
2.  **Create** your feature branch (`git checkout -b feature/NewFeature`).
3.  **Commit** your changes (`git commit -m 'Add some NewFeature'`).
4.  **Push** to the branch (`git push origin feature/NewFeature`).
5.  **Open** a Pull Request.

-----

## 🔗 Project Links

  * **Docker Hub Image:** [predxpramad/qwen-api](https://hub.docker.com/r/predxpramad/qwen-api)
  * **GitHub Repository:** [predXpramad/TinyLlama-Chat-API](https://github.com/predXpramad/TinyLlama-Chat-API)

-----
