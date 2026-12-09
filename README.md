# YoloCount Releases

This repository hosts public Windows release packages for YoloCount.

Source code, project runtime data, customer records, and credentials are not
stored here. Download the latest portable package from the Releases page.

Latest release: https://github.com/ZhangMH-coder/YoloCount/releases/latest

## Packages

- Windows x64 portable build
- CUDA12 runtime bundled by default
- ONNX Runtime 1.26
- Install the NVIDIA driver on the target PC, then run `run-check.bat`

The local build machine does not have an NVIDIA GPU driver. Local verification
therefore falls back to CPU; confirm `GPU / CUDA` on the target RTX 3070.
