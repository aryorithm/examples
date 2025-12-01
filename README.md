# Ignition Hub: Pre-Built TensorRT Engines

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)](https://ignition-hub.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Discord](https://img.shields.io/discord/81384788765712384.svg?logo=discord&color=7289DA)](https://discord.gg/your-invite-link)

Welcome to the official repository of pre-built, hyper-optimized TensorRT engines from Ignition AI. This "model zoo" is designed to give you the fastest possible path to high-performance AI inference, allowing you to skip the slow and complex engine-building step entirely.

Our core product, **[Ignition Hub](https://ignition-hub.ai)**, is a full SaaS platform that can compile *any* ONNX model into a custom TensorRT engine for your specific hardware. The engines here are a curated selection of the most popular open-source models, ready for immediate download and use.

## Why Use These Pre-Built Engines?

*   🚀 **Instant Performance:** Get a 5x-15x performance boost over native PyTorch or TensorFlow without any compilation.
*   ⏱️ **Skip the Build Step:** Building a TensorRT engine, especially with INT8 calibration, can take hours. We've done the work for you.
*   ✅ **Professionally Optimized:** These engines have been built using best practices on our enterprise-grade `Ignition Hub` platform to ensure maximum performance.
*   💰 **Cost-Effective:** Drastically reduce your cloud GPU costs by serving more requests per second on the same hardware.

---

## ⚠️ Critical Prerequisites

**WARNING:** TensorRT engines are **NOT** portable across different hardware or software environments. They are highly specific to the environment in which they were built. To use these engines, your deployment environment **MUST MATCH** the following specifications.

*   **NVIDIA GPU Architecture:** All engines are currently built for the **Ampere (e.g., A100, RTX 3080)** architecture (Compute Capability 8.0+).
*   **NVIDIA Driver Version:** `525.xx` or newer.
*   **CUDA Version:** `11.8`
*   **TensorRT Version:** `8.6.1`

***Failure to match these versions will result in errors when you try to load the engine.*** If your environment differs, you must build a custom engine using our **[Ignition Hub](https://ignition-hub.ai)** platform.

---

## How to Use an Engine

### 1. Find and Download Your Engine
Engines are organized by `model_name/precision/`. For example, to get the FP16 version of YOLOv8n, you would download the `.plan` file from:
```
./yolov8n/fp16/yolov8n.plan
```

### 2. Run Inference

You can run the engine using the standard TensorRT API in Python or C++.

#### The Standard Way (TensorRT API)

This requires some boilerplate code to manage memory and execution contexts.

```python
import tensorrt as trt
import numpy as np
# ... (additional boilerplate for memory management)

TRT_LOGGER = trt.Logger(trt.Logger.WARNING)
engine_path = "./yolov8n/fp16/yolov8n.plan"

# Load the engine
with open(engine_path, "rb") as f, trt.Runtime(TRT_LOGGER) as runtime:
    engine = runtime.deserialize_cuda_engine(f.read())

# Create an execution context
with engine.create_execution_context() as context:
    # --- This is the complex part ---
    # You need to allocate input/output buffers on the GPU,
    # copy your data from CPU to GPU, run the inference,
    # and copy the results back.
    # ... (code for buffer allocation and data transfer) ...
    
    # Assuming buffers are set up:
    # context.execute_v2(bindings=bindings)
    
    print("Inference complete (manual boilerplate required).")

```

#### The Easy Way (Using our `xInfer Runtime`)

Our **`xInfer Runtime`** SDKs (available on our paid plans) abstract away all of this complexity, allowing you to run inference in just two lines of code.

```python
# This is a preview of our simple, high-level SDK
import xinfer_runtime as xir 
import numpy as np

# 1. Load the engine once (handles all setup automatically)
model = xir.load("./yolov8n/fp16/yolov8n.plan")

# 2. Run predictions easily and repeatedly
input_image = np.random.rand(1, 3, 640, 640).astype(np.float32)
results = model.predict(input_image)

print("Inference complete. Results:")
print(results)
```

---

## Available Models

The following is a selection of popular models available in this repository. We are continuously adding more.

| Model | Task | Framework | Original Source | Precisions Available |
| :--- | :--- | :--- | :--- | :--- |
| **[ResNet-50](./resnet50)** | Image Classification | PyTorch | `torchvision.models` | `FP16`, `INT8` |
| **[YOLOv8n](./yolov8n)** | Object Detection | PyTorch | Ultralytics | `FP16`, `INT8` |
| **[BERT-base](./bert-base)** | NLP / Text Classification | PyTorch | Hugging Face | `FP16`, `INT8` |
| **[Stable Diffusion 1.5](./stable-diffusion-1.5)** | Text-to-Image | PyTorch | RunwayML | `FP16` (UNet only) |

---

## 🚀 Need a Custom Engine?

The engines in this repository are a starting point. Your specific use case will almost always benefit from a custom-built engine. Use our **[Ignition Hub](https://ignition-hub.ai)** platform when you need to:

*   **Build for a different GPU, CUDA, or TensorRT version.**
*   **Optimize your own proprietary, custom model.**
*   **Fine-tune quantization for maximum INT8 accuracy.**
*   **Target different hardware, from the latest H100 down to NVIDIA Jetson.**
*   **Automate your MLOps pipeline with our CI/CD API.**

**[Sign up for Ignition Hub and get your first 10 custom builds for free!](https://ignition-hub.ai/signup)**

---

## Community & Support

*   **Discord:** Join our [Discord Server](https://discord.gg/your-invite-link) to chat with the team and other users.
*   **GitHub Issues:** If you find a problem with one of the engines or have a request for a new open-source model, please [open an issue](https://github.com/your-org/your-repo/issues).

## License

The engines in this repository are provided under the [MIT License](./LICENSE). Please be aware of the original licenses of the models themselves.
