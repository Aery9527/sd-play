# Stable Diffusion 安裝與使用指南

本指南協助有基本程式概念的使用者，在本機從零開始執行 Stable Diffusion。
涵蓋平台：Windows（完整）、macOS、Linux（架構預留）。

---

## 什麼是 Stable Diffusion？

Stable Diffusion 是一個開源的文字生成圖像模型（text-to-image），可在消費級顯示卡上本機執行，無需付費 API。

核心概念：

- **模型（Checkpoint）**：決定畫風的主要權重檔
- **前端 UI**：提供操作介面，本指南介紹兩種主流選擇
- **LoRA / VAE**：附加的微調模型或解碼器，用於調整輸出風格

---

## 前端選擇

| 項目 | AUTOMATIC1111 | ComfyUI |
|------|--------------|---------|
| 操作方式 | 表單式介面 | 節點式工作流 |
| 學習曲線 | 低，適合入門 | 較高，但靈活 |
| 擴充性 | Extensions | 自訂節點 |
| 適合對象 | 快速上手、日常生成 | 精細控制、自動化流程 |

> 不確定選哪個？建議從 **AUTOMATIC1111** 開始，熟悉後再評估是否遷移到 ComfyUI。

---

## Windows 安裝指南

### 前置需求

**硬體**
- NVIDIA GPU，VRAM ≥ 4GB（建議 8GB+）
- 磁碟空間 ≥ 20GB（模型單檔約 2–7GB）

**軟體**
- [Git](https://git-scm.com/) — 用於下載與更新前端
- [Python 3.10.x](https://www.python.org/downloads/release/python-3106/) — **務必勾選「Add to PATH」**
- NVIDIA 顯示卡驅動（建議最新版）

> Python 版本請用 3.10.x，3.11+ 目前與部分套件相容性仍有問題。

---

### AUTOMATIC1111 WebUI

最廣泛使用的 SD 前端，一鍵啟動腳本，安裝簡單。

```bash
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
cd stable-diffusion-webui
# 首次執行會自動建立虛擬環境並安裝依賴（需等待數分鐘）
./webui-user.bat
```

啟動後瀏覽器開啟 `http://127.0.0.1:7860`。

---

### ComfyUI

節點式介面，適合需要精細控制生成流程的使用者。

```bash
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt
python main.py
```

啟動後瀏覽器開啟 `http://127.0.0.1:8188`。

---

### 模型下載

將模型（`.safetensors` 或 `.ckpt`）放入對應目錄：

| 前端 | 模型目錄 |
|------|---------|
| AUTOMATIC1111 | `stable-diffusion-webui/models/Stable-diffusion/` |
| ComfyUI | `ComfyUI/models/checkpoints/` |

推薦模型來源：[Civitai](https://civitai.com)、[Hugging Face](https://huggingface.co)

---

## macOS 安裝指南

> 本章節尚在撰寫中，目前支援 Apple Silicon（M1/M2/M3）。

---

## Linux 安裝指南

> 本章節尚在撰寫中，適用於 Ubuntu 22.04 + NVIDIA GPU。
