# Ignition AI: Official Code Examples

[![Ignition Hub](https://img.shields.io/badge/Ignition_Hub-Get_Started-blue)](https://ignition-hub.ai)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-green.svg)](./LICENSE)
[![Discord](https://img.shields.io/discord/81384788765712384.svg?logo=discord&color=7289DA)](https://discord.gg/your-invite-link)

Welcome to the official code examples repository for the Ignition AI ecosystem. This repository contains a collection of practical, real-world examples to help you get the most out of **[Ignition Hub](https://ignition-hub.ai)**, our **`xInfer Runtime`** SDKs, and our other developer tools.

Whether you're looking to run your first optimized model or integrate our platform into a complex production pipeline, you'll find a clear, well-documented example here.

## 🚀 Getting Started

All examples assume you have an active **[Ignition Hub](https://ignition-hub.ai)** account. You can sign up for free and get your first 10 custom engine builds.

To run these examples, first clone the repository:
```bash
git clone https://github.com/your-org/ignition-ai-examples.git
cd ignition-ai-examples
```

Each example is self-contained in its own directory with its own `README.md` and requirements file.

---

## Table of Contents

This repository is organized by use case and tool. Find the section that best matches your goal.

### 1. Core Concepts: The Basics

These examples cover the fundamental workflow of optimizing a model with Ignition Hub and running it with our `xInfer Runtime` SDK. **Start here if you are new.**

*   **[`01-image-classification-python`](./01-image-classification-python/)**
    *   **Goal:** Shows the complete, end-to-end "happy path."
    *   **Workflow:**
        1.  Take a pre-trained ResNet-50 model from PyTorch.
        2.  Export it to ONNX.
        3.  Upload it to Ignition Hub to create an optimized FP16 TensorRT engine.
        4.  Use the `xInfer Runtime (Python)` SDK to run inference on a sample image.
    *   **Demonstrates:** The core value proposition—making a standard model dramatically faster.

*   **[`02-object-detection-cpp`](./02-object-detection-cpp/)**
    *   **Goal:** Shows how to use our high-performance C++ SDK for a real-time application.
    *   **Workflow:**
        1.  Take a pre-trained YOLOv8 model and build an INT8 engine on Ignition Hub.
        2.  Write a simple C++ application that loads the engine using `libxinfer_runtime`.
        3.  Run inference on a video file, drawing bounding boxes on each frame.
    *   **Demonstrates:** The power and simplicity of our C++ SDK for robotics, embedded systems, or any latency-critical use case.

### 2. Advanced Features

These examples showcase the powerful, advanced features of the Ignition Hub platform.

*   **[`03-int8-calibration`](./03-int8-calibration/)**
    *   **Goal:** Shows how to maximize INT8 accuracy using a custom calibration dataset.
    *   **Workflow:**
        1.  Prepare a representative dataset of a few hundred images.
        2.  Use the Ignition Hub web UI or API to launch an INT8 build, providing this custom calibration set.
        3.  Compare the accuracy of the model with and without the custom calibrator.
    *   **Demonstrates:** A key technique for getting the best performance without sacrificing accuracy.

*   **[`04-ci-cd-automation`](./04-ci-cd-automation/)**
    *   **Goal:** Shows how to automate your MLOps pipeline using the Ignition Hub API.
    *   **Workflow:**
        1.  Includes a sample GitHub Actions workflow (`.github/workflows/build-engine.yml`).
        2.  When a new model file is pushed to the repo, the workflow automatically triggers a new build on Ignition Hub.
        3.  The resulting engine file is then downloaded and saved as a release artifact.
    *   **Demonstrates:** How to integrate Ignition Hub into a professional, automated MLOps pipeline.

### 3. Production Deployments

These examples provide templates for deploying your optimized engines in common production environments.

*   **[`05-fastapi-deployment`](./05-fastapi-deployment/)**
    *   **Goal:** Shows how to build a high-performance REST API for your model.
    *   **Workflow:**
        1.  Creates a simple web server using FastAPI.
        2.  Loads an `xInfer Runtime` model once at startup.
        3.  Exposes a `/predict` endpoint that allows users to send an image and get back JSON results.
        4.  Includes a Dockerfile for easy containerization.
    *   **Demonstrates:** A robust and scalable pattern for serving your optimized models.

*   **[`06-triton-inference-server`](./06-triton-inference-server/)**
    *   **Goal:** Shows how to deploy your engines on NVIDIA's Triton Inference Server for enterprise-grade serving.
    *   **Workflow:**
        1.  Provides the correct directory structure and `config.pbtxt` file for a TensorRT model.
        2.  Includes a `docker-compose.yml` to easily launch a Triton server with the sample model loaded.
        3.  Shows how to send inference requests to the Triton server using Triton's client library.
    *   **Demonstrates:** How to integrate `Ignition Hub`-built engines into a large-scale, enterprise MLOps infrastructure.

---

## 🚀 Need Help?

*   **Documentation:** For a deep dive into all our features and APIs, please see our full **[Documentation](https://docs.ignition-hub.ai)**.
*   **Discord:** For questions, community support, and to chat with the Ignition AI team, join our **[Discord Server](https://discord.gg/your-invite-link)**.
*   **Issues:** If you find a bug in an example or have a suggestion for a new one, please **[open an issue](https://github.com/your-org/ignition-ai-examples/issues)**. We welcome contributions!

## Contributing

We are thrilled to accept contributions from the community! If you have built a cool project using Ignition AI and want to share it, please feel free to submit a Pull Request. Please read our `CONTRIBUTING.md` guide for more details on the process.

## License

This repository is licensed under the [Apache 2.0 License](./LICENSE).
