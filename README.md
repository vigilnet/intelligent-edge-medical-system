# 智能边缘医疗护理系统  
**Intelligent Edge Medical Care System based on Eswin EIC7700**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)  
[![YOLOv11](https://img.shields.io/badge/YOLO-v11-blue)](https://github.com/ultralytics/ultralytics)  
[![RISC-V](https://img.shields.io/badge/Arch-RISC--V-green)](https://riscv.org/)

## 项目简介

本项目基于 **Eswin EIC7700-02-1154B1** 边缘计算平台，构建了一套集生理监测、AI辅助诊断与主动健康管理于一体的智能医疗护理系统。系统集成 YOLO 系列模型实现血细胞识别与眼部疾病分类，并搭载轻量化大语言模型（Qwen2-1.5B）提供智能护理建议，适用于社区、家庭及基层医疗机构。

## 主要功能

- ✅ **实时生理监测**：心率、血氧、体温、跌倒检测  
- ✅ **AI辅助诊断**：血细胞识别（YOLOv11）、眼部疾病分类（YOLOv8）  
- ✅ **智能交互**：语音 + OLED + 手机APP 多模态交互  
- ✅ **主动服务**：设备跟随、药物递送、异常预警  
- ✅ **边缘-云协同**：本地推理 + 云端分析，保护隐私

## 系统架构

```
应用层：PyQt5 UI / 报警服务 / SQLite数据库  
中间件：ONNX Runtime / HuggingFace / OpenCV  
驱动层：I2C/SPI / Wi-Fi / 传感器驱动  
硬件层：EIC7700 + ESP32 + MAX30102 + OV2640 + IMU
```

## 算法性能

| 任务 | 模型 | 指标 | 性能 |
|------|------|------|------|
| 血细胞识别 | YOLOv11 | mAP@50 | 92.4% |
| 眼部疾病分类 | YOLOv8-cls | Top-1 Acc | 99.27% |
| 大语言模型 | Qwen2-1.5B | 推理延迟 | <500ms |

## 硬件平台

- **主控**：Eswin EIC7700-02-1154B1（双核 RISC-V @1.8GHz）  
- **协处理器**：ESP32-WROOM-32D  
- **传感器**：MAX30102（血氧/心率）、OV2640（图像）、IMU（跌倒检测）  
- **通信**：Wi-Fi、RFID（MFRC522）

## 软件依赖

```bash
Python >= 3.8  
PyTorch >= 2.0  
OpenVINO >= 2023.0  
ONNX Runtime  
OpenCV  
PyQt5  
Transformers  
SQLite3
```

## 使用说明

1. **硬件连接**：按系统架构连接传感器与主控板  
2. **环境配置**：安装依赖包，导入预训练模型  
3. **启动系统**：
```bash
python main.py --mode edge --model yolov11s
```
4. **查看结果**：通过 PyQt5 界面或日志文件查看检测结果与健康建议

## 项目结构

```
├── models/           # YOLO 与 Qwen2 模型文件
├── src/              # 核心源码
│   ├── sensor/       # 传感器驱动
│   ├── inference/    # 推理引擎
│   └── ui/           # 用户界面
├── data/             # 示例数据与标注
├── docs/             # 设计文档与参考文献
└── README.md
```

## 引用数据

- **BCCD**：血细胞检测数据集（364张图像）  
- **ODIR-5K**：眼科疾病识别数据集（5000张眼底图像）

## 致谢

感谢以下开源项目与机构支持：

- [Ultralytics YOLO](https://github.com/ultralytics/ultralytics)  
- [HuggingFace Transformers](https://github.com/huggingface/transformers)  
- [OpenVINO Toolkit](https://github.com/openvinotoolkit/openvino)  
- 奕斯伟计算技术有限公司（Eswin Computing）

## 许可证

本项目基于 [MIT License](LICENSE) 开源。

---

如果这个项目对你有帮助，欢迎 ⭐ Star 和 Fork！

