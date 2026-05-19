# Stable Diffusion 安裝與使用指南

本指南協助有基本程式概念的使用者，在本機從零開始執行 Stable Diffusion。
涵蓋平台：Windows（完整）、macOS、Linux（架構預留）。

---

## Quick Navigation

- [什麼是 Stable Diffusion](#什麼是-stable-diffusion)
- [基本概念](#基本概念)
- [前端選擇](#前端選擇)
- [Windows 安裝指南](#windows-安裝指南)
  - [前置需求](#前置需求)
  - [建立虛擬環境與安裝 PyTorch](#建立虛擬環境與安裝-pytorch)
  - [安裝 SD WebUI Forge](#安裝-sd-webui-forge)
  - [修正相容性問題](#修正相容性問題)
- [開始使用](#開始使用)
  - [啟動指令](#啟動指令)
  - [下載模型](#下載模型)
  - [RTX 50xx 顯卡與模型對照](#rtx-50xx-顯卡與模型對照)
- [macOS 安裝指南](#macos-安裝指南)
- [Linux 安裝指南](#linux-安裝指南)

---

## 什麼是 Stable Diffusion？

Stable Diffusion 是一個開源的文字生成圖像模型（text-to-image），可在消費級顯示卡上本機執行，無需付費 API。你輸入一段文字描述（prompt），模型就會從噪點逐步還原出一張圖像。

[Back to top](#quick-navigation)

---

## 基本概念

在開始之前，有四個名詞會反覆出現，理解它們能避免很多困惑。

```mermaid
flowchart TD
    P["Prompt（文字描述）"] --> SD["Stable Diffusion 推理"]
    CK["Checkpoint\n（決定整體風格）"] --> SD
    VAE["VAE\n（決定色彩與細節）"] --> SD
    LO["LoRA\n（疊加風格或角色）"] --> SD
    CN["ControlNet\n（控制構圖與姿態）"] --> SD
    SD --> IMG["生成圖像"]
    style CK fill:#d4edda,stroke:#28a745,color:#155724
    style VAE fill:#fff3cd,stroke:#ffc107,color:#856404
    style LO fill:#e3f2fd,stroke:#1976d2,color:#0d47a1
    style CN fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

### Checkpoint（主模型）

整個生成流程的核心，決定圖像的整體畫風與能力。你選哪個 Checkpoint，基本上就決定了「這張圖會長什麼調性」。

- 不同 Checkpoint 對應不同風格：寫實人像、動漫、油畫、概念設計⋯⋯
- 常見格式：`.safetensors`（推薦）、`.ckpt`
- 主流版本：**SD 1.5**（輕量、生態豐富）、**SDXL**（畫質更高，需要更多 VRAM）

### LoRA

輕量的附加模型，在不改動 Checkpoint 的情況下「疊加」特定風格、角色或概念。

- 單檔通常只有 10–200 MB，可同時疊加多個
- 常見用途：固定特定角色外觀、套用特定畫師風格、強化特定物件細節
- 使用方式：放入 `models/Lora/` 後，在 prompt 裡加入 `<lora:filename:權重>` 觸發

### VAE（Variational Autoencoder）

負責將 SD 內部的「潛在空間數據」解碼為最終像素圖像。VAE 的品質直接影響色彩飽和度與細節銳利度。

- 部分 Checkpoint 已內建優化過的 VAE，不需額外載入
- 若圖像顏色偏灰或細節模糊，通常換一個 VAE 即可改善
- 最常用的通用 VAE：`vae-ft-mse-840000-ema-pruned`

### ControlNet

讓你用「控制圖」精確指定構圖、姿態或線條，取代純靠 prompt 碰運氣的方式。

| 控制類型 | 輸入什麼 | 控制什麼 |
|---------|---------|---------|
| Canny / Lineart | 線稿圖 | 物件輪廓 |
| Depth | 深度圖 | 空間層次感 |
| OpenPose | 骨架圖 | 人物姿態 |
| Tile | 低解析度原圖 | 細節修復／放大 |

> 新手可以先不裝 ControlNet 模型，等熟悉基本生成流程後再加入。

[Back to top](#quick-navigation)

---

## 前端選擇

| 項目 | SD WebUI Forge | AUTOMATIC1111 | ComfyUI |
|------|---------------|--------------|---------|
| 基於 | AUTOMATIC1111 fork | 原版 | 獨立專案 |
| 操作方式 | 表單式介面 | 表單式介面 | 節點式工作流 |
| 學習曲線 | 低 | 低 | 較高，但靈活 |
| Python 3.12 支援 | ✓ | 需手動修正 | ✓ |
| 維護狀態 | 活躍維護 | 較不活躍 | 活躍維護 |
| 適合對象 | 推薦入門首選 | 廣泛資源，但有依賴問題 | 精細控制、自動化流程 |

```mermaid
flowchart TD
    A[開始使用 SD] --> B{需要節點式工作流？}
    B -->|否| C[SD WebUI Forge]
    B -->|是| D[ComfyUI]
    style C fill:#d4edda,stroke:#28a745,color:#155724
    style D fill:#e3f2fd,stroke:#1976d2,color:#0d47a1
```

> **Windows 使用者推薦 SD WebUI Forge**：AUTOMATIC1111 依賴的上游倉庫（`Stability-AI/stablediffusion`）已從 GitHub 移除，導致安裝時無法 clone 核心元件。Forge 是其活躍維護的 fork，完整支援 Python 3.10–3.12。

[Back to top](#quick-navigation)

---

## Windows 安裝指南

**測試環境：** Python 3.12、NVIDIA RTX 5080（Blackwell）、驅動 591.44 / CUDA 13.1

```mermaid
flowchart LR
    A[安裝前置需求] --> B[建立 venv]
    B --> C[安裝 PyTorch]
    C --> D[Clone Forge]
    D --> E[修正相容性]
    E --> F[首次啟動]
    F --> G[放入模型]
    G --> H[開始生成]
```

---

### 前置需求

**硬體**
- NVIDIA GPU，VRAM ≥ 4 GB（建議 8 GB+）
- 磁碟空間 ≥ 30 GB（含模型，單檔約 2–7 GB）

**軟體**

| 軟體 | 需求 | 備注 |
|------|------|------|
| [Git](https://git-scm.com/) | 最新版 | 安裝時使用預設選項即可 |
| [Python](https://www.python.org/downloads/) | 3.10 – 3.12 | 安裝時**務必勾選「Add to PATH」** |
| NVIDIA 顯示卡驅動 | 最新版 | 確保支援 CUDA 12.1+ |

安裝完成後確認版本：

```bash
git --version
python --version
nvidia-smi
```

---

### 建立虛擬環境與安裝 PyTorch

所有套件安裝於獨立的 venv，不影響系統 Python。

```bash
# 建立 venv（路徑可自訂）
python -m venv C:\stable-diffusion-webui\venv
```

根據你的 GPU 世代選擇對應的 PyTorch 版本：

```bash
# RTX 50xx（Blackwell，sm_120）— CUDA 12.8
C:\stable-diffusion-webui\venv\Scripts\pip.exe install torch torchvision --index-url https://download.pytorch.org/whl/cu128

# RTX 20xx / 30xx / 40xx（Ampere / Ada Lovelace）— CUDA 12.1
# C:\stable-diffusion-webui\venv\Scripts\pip.exe install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```

驗證 GPU 可用：

```bash
C:\stable-diffusion-webui\venv\Scripts\python.exe -c "import torch; print(torch.cuda.get_device_name(0))"
```

---

### 安裝 SD WebUI Forge

```bash
git clone https://github.com/lllyasviel/stable-diffusion-webui-forge.git C:\sd-forge
```

---

### 修正相容性問題

Forge 的 `requirements_versions.txt` 鎖定了數個與 Python 3.12 / NumPy 2.x 不相容的套件版本，需要手動調整。

**Step 1：預裝相容套件**

```bash
# scikit-image 0.24+ 才支援 NumPy 2.x
C:\stable-diffusion-webui\venv\Scripts\pip.exe install "scikit-image==0.24.0" joblib --prefer-binary

# CLIP 的 setup.py 需要 --no-build-isolation 才能在 Python 3.12 下安裝
C:\stable-diffusion-webui\venv\Scripts\pip.exe install --no-build-isolation "https://github.com/openai/CLIP/archive/d50d76daa670286dd6cacf3bcd80b5e4823fc8e1.zip"
```

**Step 2：修改 `C:\sd-forge\requirements_versions.txt`**

找到以下兩行並修改：

```diff
- numpy==1.26.2
+ numpy

- scikit-image==0.21.0
+ scikit-image==0.24.0
```

**Step 3：首次啟動（安裝剩餘依賴）**

```bash
C:\stable-diffusion-webui\venv\Scripts\python.exe C:\sd-forge\launch.py --skip-python-version-check --skip-torch-cuda-test
```

首次啟動會安裝剩餘套件，完成後瀏覽器自動或手動開啟 `http://127.0.0.1:7860`。

[Back to top](#quick-navigation)

---

## 開始使用

### 啟動指令

每次使用前執行以下指令啟動 Forge：

```bash
C:\stable-diffusion-webui\venv\Scripts\python.exe C:\sd-forge\launch.py --skip-python-version-check --skip-torch-cuda-test
```

啟動後在瀏覽器開啟 `http://127.0.0.1:7860`。

> **提示：** 可將上述指令存成 `.bat` 檔放在桌面方便點擊啟動。

---

### 下載模型

模型放入以下目錄後，在 WebUI 右上角點「🔄 Refresh」即可看到：

| 類型 | 放置路徑 |
|------|---------|
| 主模型（Checkpoint） | `C:\sd-forge\models\Stable-diffusion\` |
| LoRA | `C:\sd-forge\models\Lora\` |
| VAE | `C:\sd-forge\models\VAE\` |
| ControlNet | `C:\sd-forge\models\ControlNet\` |

**推薦模型來源：**

- [Civitai](https://civitai.com) — 社群模型，涵蓋各種風格，需登入才能下載
- [Hugging Face](https://huggingface.co) — 官方及研究用模型，無需登入

**入門推薦模型（擇一）：**

| 模型系列 | 特性 | 檔案大小 |
|---------|------|---------|
| SD 1.5 系（如 Realistic Vision） | 速度快、資源需求低 | ~2 GB |
| SDXL 系（如 DreamShaper XL） | 畫質更細緻，需較多 VRAM | ~6 GB |

---

### RTX 50xx 顯卡與模型對照

| 模型 | 最低 VRAM | RTX 5070（12 GB） | RTX 5080（16 GB） | RTX 5090（32 GB） |
|------|:--------:|:-----------------:|:-----------------:|:-----------------:|
| [SD 1.5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) | 4 GB | ✅ 批次生成 | ✅ 批次生成 | ✅ 無限制 |
| [SDXL](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | 8 GB | ✅ 1024×1024 | ✅ 高解析度 + 批次 | ✅ 無限制 |
| [SDXL + Refiner](https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0) | 12 GB | ⚠️ 記憶體緊張 | ✅ | ✅ |
| [SD 3.5 Medium](https://huggingface.co/stabilityai/stable-diffusion-3.5-medium) | 10 GB | ✅ | ✅ | ✅ |
| [FLUX.1 dev（fp8 量化）](https://huggingface.co/black-forest-labs/FLUX.1-dev) | 10 GB | ✅ | ✅ | ✅ |
| [SD 3.5 Large（fp16）](https://huggingface.co/stabilityai/stable-diffusion-3.5-large) | 22 GB | ❌ | ⚠️ 需量化 | ✅ |
| [FLUX.1 dev（fp16 完整）](https://huggingface.co/black-forest-labs/FLUX.1-dev) | 24 GB | ❌ | ❌ | ✅ |

**圖例說明：**
- ✅ 可正常使用
- ⚠️ 可運行，但受限：SDXL + Refiner 建議分步載入；SD 3.5 Large 需搭配 fp8/nf4 量化
- ❌ VRAM 不足，不建議嘗試

> **新手建議路徑：**
> - RTX 5070 / 5080：從 **SDXL** 或 **FLUX.1 fp8** 入門，畫質與相容性平衡最佳
> - RTX 5090：可直接嘗試 **FLUX.1 fp16** 或 **SD 3.5 Large**，最高品質

[Back to top](#quick-navigation)

---

## macOS 安裝指南

> 本章節尚在撰寫中，目前支援 Apple Silicon（M1/M2/M3）。

[Back to top](#quick-navigation)

---

## Linux 安裝指南

> 本章節尚在撰寫中，適用於 Ubuntu 22.04 + NVIDIA GPU。

[Back to top](#quick-navigation)
