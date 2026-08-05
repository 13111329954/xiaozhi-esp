# 小智 AI 聊天机器人 - 项目总结

## 项目概述

**小智 (XiaoZhi)** 是一个基于 ESP32 系列芯片的开源 AI 语音聊天机器人项目，版本 **v2.2.4**。它作为语音交互入口，利用 Qwen / DeepSeek 等大模型的 AI 能力，通过 MCP (Model Context Protocol) 协议实现多端设备控制。

- **仓库地址**: [https://github.com/13111329954/xiaozhi-esp](https://github.com/13111329954/xiaozhi-esp)
- **项目版本**: v2.2.4
- **开发框架**: ESP-IDF (Espressif IoT Development Framework)
- **开源协议**: 详见 [LICENSE](LICENSE)

---

## 技术架构

| 模块 | 说明 |
|------|------|
| **主控芯片** | ESP32 系列 (ESP32 / ESP32-C3 / ESP32-S3 / ESP32-C5 / ESP32-C6 / ESP32-P4) |
| **通信协议** | WebSocket 或 MQTT+UDP 双协议支持 |
| **音频编解码** | OPUS 编解码 |
| **语音交互** | 流式 ASR（语音识别）+ LLM（大语言模型）+ TTS（语音合成） |
| **离线唤醒** | ESP-SR 离线语音唤醒引擎 |
| **声纹识别** | 3D Speaker 声纹识别，可识别当前说话人身份 |
| **显示支持** | OLED / LCD 显示屏，支持表情与文字显示 |
| **MCP 协议** | 设备端 MCP 实现设备控制（音量、灯光、电机、GPIO 等）；云端 MCP 扩展大模型能力（智能家居、PC 桌面操作、知识搜索、邮件等） |
| **多语言** | 支持中文、英文、日文三种语言 |
| **OTA 升级** | 支持固件 OTA 在线升级与 Asset 资源动态下载 |

### 目录结构

```
xiaozhi-esp32/
├── main/                   # 主程序源码
│   ├── application.h/cpp   # 应用主类，事件循环核心
│   ├── audio/              # 音频处理模块（编解码、唤醒词、音频服务）
│   ├── boards/             # 95 种硬件板卡适配配置
│   ├── display/            # 显示屏驱动（OLED/LCD/表情显示）
│   ├── led/                # LED 灯效控制
│   ├── protocols/          # 通信协议（WebSocket/MQTT）
│   ├── assets.h/cpp        # 资源管理
│   ├── mcp_server.h/cpp    # MCP 服务端
│   ├── settings.h/cpp      # 系统设置
│   └── ota.h/cpp           # OTA 在线升级
├── partitions/v2/          # v2 版本分区表（支持 8M/16M/32M Flash）
├── scripts/                # 构建与工具脚本
├── docs/                   # 项目文档
├── CMakeLists.txt          # CMake 构建配置
└── sdkconfig.defaults.*    # 各芯片平台默认配置
```

---

## 核心功能

1. **双网络接入**: Wi-Fi + ML307 Cat.1 4G 蜂窝网络
2. **离线语音唤醒**: 基于 ESP-SR 的本地唤醒词检测
3. **双协议通信**: WebSocket（实时性优先）与 MQTT+UDP（低功耗场景）
4. **OPUS 音频编解码**: 高效的音频压缩传输
5. **流式语音对话**: ASR → LLM → TTS 端到端流式架构
6. **声纹识别**: 3D Speaker 模型识别说话人身份
7. **屏幕显示**: OLED/LCD 屏幕驱动，支持自定义表情
8. **电池管理**: 电量检测与电源管理
9. **多语言**: 中/英/日三语切换
10. **MCP 设备控制**: 通过 MCP 协议控制 GPIO、电机、灯光、音量等外设
11. **云端 MCP 扩展**: 智能家居控制、PC 桌面操作、知识搜索、邮件收发等
12. **自定义资源**: 支持自定义唤醒词、字体、表情、背景，可在线更新

---

## 硬件支持

项目支持 **95 种**开源硬件板卡（截至当前版本），涵盖：

- **乐鑫官方**: ESP32-BOX、ESP32-BOX-3、ESP32-BOX-Lite、ESP32-S3-Korvo-2、ESP32-P4-Function-EV-Board 等
- **M5Stack**: CoreS3、AtomS3R、AtomMatrix、Cardputer、Tab5 等
- **立创开发板**: 立创·实战派 ESP32-S3、立创 C3 等
- **LILYGO**: T-Circle-S3、T-CameraPlus-S3、T-Display-S3-Pro 等
- **微雪电子**: Waveshare 系列
- **正点原子**: 多款 ESP32-S3 开发板
- **神奇按钮**: 2.4/2.5/C3 系列
- **面包板方案**: 多款手工搭建方案
- **其他社区硬件**: 璀璨·AI 吊坠、无名科技星智系列、SenseCAP Watcher 等

---

## 分区表 (v2)

v2 版本新增 `assets` 分区，用于存储网络加载的自定义资源：

| Flash 大小 | OTA_0 | OTA_1 | Assets | 适用芯片 |
|-----------|-------|-------|--------|---------|
| 8MB | 3MB | 3MB | 2MB | 通用 |
| 16MB | 4MB | 4MB | 8MB | 通用 |
| 16MB (C3) | 4MB | 4MB | 4MB | ESP32-C3 |
| 32MB | 4MB | 4MB | 16MB | 通用 |

---

## 代码统计

- **源文件数量**: 286 个 C/C++/头文件
- **支持板卡**: 95 种
- **主程序代码**: 约 6200+ 行板卡配置代码

---

## 快速开始

1. 安装 [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) 开发环境
2. 选择目标芯片（如 ESP32-S3）
3. 配置 `sdkconfig`（各芯片有对应的默认配置）
4. 编译烧录: `idf.py build flash`
5. 设备首次启动后会自动下载所需资源

详细教程请参考:
- [小智 AI 聊天机器人百科全书 (飞书)](https://ccnphfhqs21z.feishu.cn/wiki/F5krwD16viZoF0kKkvDcrZNYnhb)
- [bilibili 视频教程](https://www.bilibili.com/video/BV1XnmFYLEJN/)

---

## 相关链接

- 自定义 Assets 生成器: [https://github.com/78/xiaozhi-assets-generator](https://github.com/78/xiaozhi-assets-generator)
- ESP-SR 语音识别: [https://github.com/espressif/esp-sr](https://github.com/espressif/esp-sr)
- 3D Speaker 声纹识别: [https://github.com/modelscope/3D-Speaker](https://github.com/modelscope/3D-Speaker)
