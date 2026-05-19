# Stable Diffusion README 設計文件

**日期：** 2026-05-19
**目標：** 撰寫 sd-play 專案的 README.md，涵蓋 Stable Diffusion 從頭到尾的安裝與使用方式

---

## 目標讀者

有基本程式概念的使用者（會開終端機、知道環境變數）。

---

## 採用結構：方案 C（總覽頁 + 平台優先）

```
README.md
├── 什麼是 Stable Diffusion
├── 前端比較表（AUTOMATIC1111 vs ComfyUI）
├── Windows 安裝指南（完整）
│   ├── 前置需求（硬體、驅動、Git、Python）
│   ├── AUTOMATIC1111 安裝步驟（簡介+連結）
│   └── ComfyUI 安裝步驟（簡介+連結）
├── macOS 安裝指南（佔位，待補）
└── Linux 安裝指南（佔位，待補）
```

---

## 各段落設計

### 第一段：頁首與 SD 簡介

- 一句話說明本指南用途與涵蓋平台
- Stable Diffusion 核心概念：Checkpoint、前端 UI、LoRA/VAE

### 第二段：前端比較表

- AUTOMATIC1111 vs ComfyUI 對比表（操作方式、學習曲線、擴充性、適合對象）
- 預設建議：新手從 AUTOMATIC1111 開始

### 第三段：Windows 前置需求

- 硬體：NVIDIA GPU VRAM ≥ 4GB（建議 8GB+），磁碟 ≥ 20GB
- 軟體：Git、Python 3.10.x（含 PATH 注意事項）、NVIDIA 驅動
- 警告：Python 3.11+ 相容性問題

### 第四段：Windows 兩前端安裝步驟

- AUTOMATIC1111：git clone + webui-user.bat，瀏覽器 7860
- ComfyUI：git clone + pip install + python main.py，瀏覽器 8188

### 第五段：模型下載 + 平台佔位

- 各前端的模型放置目錄對照表
- 推薦來源：Civitai、Hugging Face
- macOS / Linux 佔位章節

---

## 實作範圍

- **本次實作：** Windows 完整內容 + 三平台骨架
- **待補：** macOS（Apple Silicon）、Linux（Ubuntu 22.04 + NVIDIA）
