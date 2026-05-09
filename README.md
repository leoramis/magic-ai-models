# 🚀 SafeFrame AI Engine

This repository hosts the optimized AI models used by the **SafeFrame Figma Plugin**.

## 🧠 Model Information
- **Name:** IS-Net (Dichotomous Image Segmentation)
- **Format:** ONNX (Optimized for Web)
- **Target Task:** Highly accurate background removal.
- **Input Resolution:** 1024x1024 pixels.

## 🛠️ Optimization Details
The model has been converted from PyTorch (`.pth`) to ONNX using **Opset 18** and optimized with `onnxslim` to ensure:
1. **Faster inference** in the browser.
2. **Reduced file size** for quicker loading.
3. **Cross-browser compatibility** via `onnxruntime-web`.

## 📦 Usage
The models are stored in the **Releases** section of this repository to bypass GitHub's LFS and standard file size limits.

---
*Powered by SafeFrame Magic Tools.*
