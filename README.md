<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=180&section=header&text=🦁%20非洲野生动物检测&fontSize=50&fontColor=ffffff&fontAlignY=35" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/YOLOv8s-00FFFF?style=for-the-badge" alt="YOLOv8s"/>
  <img src="https://img.shields.io/badge/Pico-FF4081?style=for-the-badge" alt="Pico"/>
</p>

<p align="center">
  <strong>基于 YOLOv8s Pico 的非洲野生动物识别系统</strong>
</p>

---

## 📖 项目简介

本项目基于 YOLOv8s Pico 轻量化模型，实现了对非洲野生动物的检测与识别。项目针对边缘部署场景优化，在保持较高检测精度的同时大幅降低模型计算量，适用于野生动物保护、生态监测等应用。

## ✨ 功能特性

- 🦁 支持多种非洲野生动物的检测与分类
- ⚡ YOLOv8s Pico 轻量化模型，适合边缘设备部署
- 🎯 高精度目标检测
- 📷 支持图片和视频输入
- 🔧 易于扩展和定制

## 📁 项目结构

```
YOLOv8s-Pico-African-Wildlife/
├── datasets/           # 数据集目录
├── models/             # 模型配置文件
├── train.py            # 训练脚本
├── predict.py          # 预测脚本
└── .gitignore
```

## 🚀 快速开始

### 环境要求

- Python >= 3.8
- PyTorch >= 1.8
- Ultralytics

### 安装依赖

```bash
pip install ultralytics opencv-python pillow
```

### 模型训练

```bash
from ultralytics import YOLO

model = YOLO('yolov8s-pico.pt')
model.train(data='wildlife.yaml', epochs=100, imgsz=640)
```

### 模型预测

```bash
python predict.py --source test_image.jpg --conf 0.5
```

## 🦒 支持的动物类别

| 类别 | 英文名 |
|------|--------|
| 🦁 狮子 | Lion |
| 🐘 大象 | Elephant |
| 🦒 长颈鹿 | Giraffe |
| 🦓 斑马 | Zebra |
| 🦏 犀牛 | Rhino |
| 🐃 水牛 | Buffalo |
| 🐆 猎豹 | Cheetah |

## 📊 模型性能

| 指标 | 数值 |
|------|------|
| mAP@0.5 | ~85% |
| 推理速度 | ~120 FPS (GPU) |
| 模型大小 | ~6 MB |

## 📝 使用说明

1. 准备非洲野生动物数据集
2. 配置 `wildlife.yaml` 数据集路径
3. 运行训练脚本进行模型训练
4. 使用预测脚本进行推理

---

<p align="center">
  <i>⭐ 保护野生动物，从 AI 开始！</i>
</p>
