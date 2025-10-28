🧾 BUILD_MANIFEST.md
# PyTorch Blackwell Build Manifest
**Project:** GSIN / AiOne  
**Build Name:** torch-2.10.0a0+gite67e3d9  
**Build Type:** Custom Source Build (RTX 5080 / CUDA 12.4 Compatible)  
**Build Date:** 2025-10-27  
**Author:** Kent "The Architect" Stone  

---

## 🔧 System Configuration
| Component | Details |
|------------|----------|
| **Python** | 3.10.11 |
| **CUDA Toolkit** | 12.4 |
| **cuDNN** | Auto-detected (from CUDA 12.4 path) |
| **GPU** | NVIDIA GeForce RTX 5080 (sm_120) |
| **Compiler** | MSVC 19.x (Visual Studio 2022 Build Tools) |
| **CMake** | 3.29+ |
| **Torch Version** | 2.10.0a0+gite67e3d9 |
| **Commit Hash** | e67e3d9 |
| **Device Verified** | ✅ CUDA available: True |

---

## 🧩 Build Environment
```bash
set TORCH_CUDA_ARCH_LIST=8.9;12.0
python setup.py bdist_wheel


Dependencies resolved:

cudart64_12.dll

nvrtc64_120_0.dll

nvJitLink_120_0.dll

Verified via DependenciesGui.exe and torch.cuda.is_available()

🧠 Verification
python -c "import torch; print(torch.__version__); print('CUDA available:', torch.cuda.is_available()); print('Device:', torch.cuda.get_device_name(0))"


Result:

2.10.0a0+gite67e3d9
CUDA available: True
CUDA device: NVIDIA GeForce RTX 5080

🔒 Integrity

SHA256:

6202cfa3f4dac89e87bd21b754b3778288849428576e1bfd1dc11de4cfee421d


Stored copies:

Private GitHub Repository (torch-blackwell-5080)

Physical Backup (USB thumb drive, encrypted)
