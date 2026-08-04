# xiaozhi-esp 软件架构详细分析

> 基于 `arena/019fca8a-xiaozhi-esp` 分支，代码快照分析日期：2026-08-04  
> 项目名称：小智 AI 聊天机器人（XiaoZhi ESP32 Voice Assistant）

---

## 1. 项目概述

`xiaozhi-esp` 是一个基于 ESP32 系列芯片的开源 AI 语音助手固件，采用 **ESP-IDF 5.4+** 开发，支持 ESP32-S3 / ESP32-P4 / ESP32-C3 / ESP32-C6 等多平台。项目主要功能包括：

- **流式语音交互**：ASR（自动语音识别）+ LLM（大模型）+ TTS（语音合成）
- **离线唤醒词检测**：基于 ESP-SR（ESP32 Speech Recognition）
- **双协议通信**：WebSocket 或 MQTT + UDP 混合协议
- **MCP 协议物联网控制**：设备端与云端通过 Model Context Protocol 交互
- **多语言支持**：中/英/日文，支持多种显示（OLED / LCD / TFT）
- **硬件抽象层**：支持 70+ 开源开发板

---

## 2. 整体架构分层

```
┌─────────────────────────────────────────────────────────────┐
│                      Application (应用层)                     │
│         事件驱动的主状态机 + 协议抽象 + 音频服务调度           │
├─────────────────────────────────────────────────────────────┤
│  Protocol Layer (协议层)  │  Audio Layer (音频层)             │
│  Websocket / MQTT+UDP    │  AudioCodec / AudioService      │
│  JSON + OPUS 二进制帧     │  Opus 编解码 + AEC + VAD         │
├─────────────────────────────────────────────────────────────┤
│  Board Abstraction (硬件抽象层)                              │
│  Board / Display / Led / AudioCodec / Network / Camera      │
├─────────────────────────────────────────────────────────────┤
│  ESP-IDF / FreeRTOS / LVGL / ESP-SR / ESP-OPUS              │
│  底层驱动与系统服务                                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 核心模块分析

### 3.1 应用主控层 — `Application`

**文件**：`main/application.h`、`main/application.cc`

`Application` 是整个固件的 **单例主控制器**（Singleton），采用 **事件驱动 + 状态机** 架构：

- **主事件组**（`EventGroupHandle_t event_group_`）使用 13 个事件位（bit flags）控制异步任务间协作：
  - `MAIN_EVENT_SCHEDULE`：主任务调度
  - `MAIN_EVENT_SEND_AUDIO`：音频发送队列可用
  - `MAIN_EVENT_WAKE_WORD_DETECTED`：唤醒词检测
  - `MAIN_EVENT_VAD_CHANGE`：语音活动检测变化
  - `MAIN_EVENT_NETWORK_CONNECTED/DISCONNECTED`
  - `MAIN_EVENT_ACTIVATION_DONE`：设备激活完成
  - `MAIN_EVENT_STATE_CHANGED`：设备状态变化
  - `MAIN_EVENT_TOGGLE_CHAT` / `START_LISTENING` / `STOP_LISTENING`

- **状态机**（`DeviceStateMachine`）：
  - `kDeviceStateUnknown` → `Starting` → `WifiConfiguring` → `Activating` → `Idle`
  - 语音交互状态流转：`Idle` ↔ `Connecting` ↔ `Listening` ↔ `Speaking`
  - 升级状态：`Upgrading`
  - 音频测试：`AudioTesting`

- **线程安全调度机制**：
  - `Schedule()` 方法将回调函数压入 `main_tasks_` 队列，通过 `MAIN_EVENT_SCHEDULE` 在主任务中安全执行，避免多任务直接访问 UI/协议对象。

**关键流程**：

```
Initialize()
  ├─ Board 初始化（显示 / 音频编解码器 / LED / 网络）
  ├─ 设置音频服务回调（发送队列可用、唤醒词、VAD 变化）
  ├─ 注册网络事件回调（扫描 / 连接 / 断开 / 蜂窝事件）
  ├─ 启动时钟定时器（状态栏更新）
  ├─ 启动网络（异步）
  └─ 主循环 Run() 永不返回
```

---

### 3.2 设备状态机 — `DeviceStateMachine`

**文件**：`main/device_state.h`、`main/device_state_machine.cc`

- 使用 `std::atomic<DeviceState>` 保证状态原子可见性
- 支持 **状态变化监听器**（Observer 模式）：`AddStateChangeListener()`
- 严格校验状态转换合法性（`IsValidTransition()`），防止非法跳转
- 提供状态名称字符串映射（`GetStateName()`）用于日志

---

### 3.3 协议抽象层 — `Protocol`

**文件**：`main/protocols/protocol.h`、`protocol.cc`

协议层采用 **抽象基类 + 策略模式**：

```cpp
class Protocol {
public:
    virtual bool Start() = 0;
    virtual bool OpenAudioChannel() = 0;
    virtual void CloseAudioChannel(bool send_goodbye = true) = 0;
    virtual bool SendAudio(std::unique_ptr<AudioStreamPacket> packet) = 0;
    // 回调注册：IncomingAudio / IncomingJson / AudioChannelOpened / Closed / NetworkError
};
```

支持两种实现：

- **`WebsocketProtocol`**：`main/protocols/websocket_protocol.cc`
  - 基于 ESP-IDF `WebSocket` 组件
  - 支持协议版本 1（纯 Opus 数据）、版本 2（`BinaryProtocol2` 带时间戳）、版本 3（`BinaryProtocol3` 简化格式）
  - 握手流程：`hello` → 等待服务器 `hello`（含 `session_id`、`audio_params`）→ 通道打开成功
  - 通过 `EventGroup` 同步握手超时（10 秒）

- **`MqttProtocol`**：`main/protocols/mqtt_protocol.cc`
  - 基于 ESP-IDF MQTT + UDP 混合传输
  - 使用 AES 加密（`mbedtls_aes_context`）
  - 具有自动重连机制（`reconnect_timer_`，间隔 60 秒）
  - 支持服务器端时间戳同步（用于服务器 AEC）

**二进制协议格式**：

```c
// 版本 2
struct BinaryProtocol2 {
    uint16_t version;        // 协议版本
    uint16_t type;           // 0=OPUS, 1=JSON
    uint32_t reserved;
    uint32_t timestamp;      // 毫秒时间戳（服务器 AEC）
    uint32_t payload_size;
    uint8_t payload[];
};

// 版本 3
struct BinaryProtocol3 {
    uint8_t type;
    uint8_t reserved;
    uint16_t payload_size;
    uint8_t payload[];
};
```

---

### 3.4 音频服务层 — `AudioService`

**文件**：`main/audio/audio_service.h`、`audio_service.cc`

音频服务是整个系统的 **数据流核心**，采用 **多任务并行处理** 架构：

```
麦克风输入 (MIC)
  ↓ AudioCodec::InputData()
  ↓ 输入重采样（若输入采样率 ≠ 16K）
  ↓
  ├─ WakeWord 任务（AS_EVENT_WAKE_WORD_RUNNING）
  │     → ESP-SR / AFE 唤醒词检测
  │     → 检测到后触发 MAIN_EVENT_WAKE_WORD_DETECTED
  │
  └─ AudioProcessor 任务（AS_EVENT_AUDIO_PROCESSOR_RUNNING）
        → AFE 音频处理（降噪 / AEC / VAD）
        → 输出 PCM 数据 → PushTaskToEncodeQueue()
              ↓
        编码队列 (audio_encode_queue_)
              ↓ OpusCodecTask()
        发送队列 (audio_send_queue_)
              ↓ Application::SendAudio()
        服务器

服务器返回 Opus 数据
  ↓ Protocol::OnIncomingAudio()
  ↓ 解码队列 (audio_decode_queue_)
  ↓ OpusCodecTask() → Opus 解码 → 输出重采样 → 播放队列
  ↓ AudioCodec::OutputData()
  ↓ 扬声器播放
```

**关键任务**：

| 任务名称 | 优先级 | 核心 | 描述 |
|---------|--------|------|------|
| `audio_input` | 8 | Core 0 | 麦克风数据读取、重采样、分发到唤醒词/处理器 |
| `audio_output` | 4 | — | 扬声器数据播放、功耗控制 |
| `opus_codec` | 2 | — | Opus 编解码、队列管理、时间戳处理 |

**音频处理链路**：

- **输入重采样**：`esp_ae_rate_cvt_open()`，将麦克风输入（如 48K）重采样到 16K
- **输出重采样**：将服务器下发的 24K 音频重采样到设备输出采样率
- **AEC（回声消除）**：可配置 `CONFIG_USE_DEVICE_AEC`（设备端 AFE 处理）或 `CONFIG_USE_SERVER_AEC`（服务器端通过时间戳处理）
- **VAD（语音活动检测）**：`audio_processor_->OnVadStateChange()` 回调触发 `MAIN_EVENT_VAD_CHANGE`

---

### 3.5 音频编解码器抽象 — `AudioCodec`

**文件**：`main/audio/audio_codec.h`、`audio_codec.cc`

- 抽象基类，封装 ESP-IDF `i2s_std` 驱动
- 提供输入/输出启用控制（`EnableInput` / `EnableOutput`）
- 支持双工（`duplex_`）和输入参考（`input_reference_`）模式
- 功耗管理：15 秒无输入/输出自动关闭 I2S 时钟（`audio_power_timer_`）

---

### 3.6 硬件抽象层 — `Board`

**文件**：`main/boards/common/board.h`、`board.cc`

采用 **抽象工厂模式**（`create_board()`）：

```cpp
class Board {
public:
    static Board& GetInstance();
    virtual AudioCodec* GetAudioCodec() = 0;
    virtual Display* GetDisplay() = 0;
    virtual Led* GetLed();
    virtual Camera* GetCamera();
    virtual NetworkInterface* GetNetwork() = 0;
    virtual void StartNetwork() = 0;
    virtual void SetPowerSaveLevel(PowerSaveLevel level) = 0;
};
```

- 每个开发板（如 `esp-box-3`、`m5stack-core-s3`、`waveshare` 等）实现自己的 `Board` 子类
- 显示（`Display`）、LED（`Led`）、摄像头（`Camera`）均为可选抽象接口
- 提供 `NoDisplay`、`NoLed` 默认实现，保证无硬件时的安全运行
- 网络接口抽象：支持 WiFi、蜂窝（4G/ML307）、以太网等，通过 `NetworkInterface` 统一管理

---

### 3.7 显示系统 — `Display`

**文件**：`main/display/display.h`、`display.cc`

- 抽象基类，支持 OLED（`oled_display`）、LCD（`lcd_display`）、LVGL TFT（`lvgl_display`）
- 提供状态栏、聊天消息、表情、通知等统一接口
- 使用 `DisplayLockGuard` 确保多任务访问时的线程安全（超时 30 秒）
- 支持主题切换（`Theme`）、省电模式（`SetPowerSaveMode`）

**显示内容结构**：

```
状态栏 (Status Bar)
├── 网络状态图标
├── 电池电量
└── 系统状态文字

聊天区域 (Chat Area)
├── 用户消息 (role: user)
├── 助手消息 (role: assistant)  → 显示 LLM 返回的文本
└── 系统消息 (role: system)   → 错误 / 通知 / 激活码

表情区域 (Emotion)
└── 基于 emoji 字符串（如 "happy", "neutral", "triangle_exclamation"）显示不同表情
```

---

### 3.8 唤醒词检测 — `WakeWord`

**文件**：`main/audio/wake_word.h`、`audio_service.cc`

- 抽象基类，根据芯片平台选择实现：
  - ESP32-S3 / P4：支持 `AfeWakeWord`（AFE 硬件加速唤醒）或 `CustomWakeWord`（自定义模型）
  - 其他平台：`EspWakeWord`（基于 ESP-SR 软件实现）
- 通过 `SetModelsList()` 从 `assets` 分区加载 `.srmodel` 模型文件
- 检测到唤醒词后触发回调，应用层收到后执行 `HandleWakeWordDetectedEvent()`

---

### 3.9 音频处理器 — `AudioProcessor`

**文件**：`main/audio/audio_processor.h`

- 抽象接口，封装音频前处理（降噪、AEC、VAD、重采样等）
- 实现包括：
  - `AfeAudioProcessor`（使用 ESP-AFE 硬件加速，适用于 S3/P4）
  - `NoAudioProcessor`（无处理直通，适用于资源受限平台）
- 提供 `EnableDeviceAec()` 开关设备端回声消除

---

### 3.10 MCP 服务器 — `McpServer`

**文件**：`main/mcp_server.h`、`mcp_server.cc`

`McpServer` 实现了设备端的 **MCP（Model Context Protocol）服务器**：

- 工具注册：`AddTool()`、`AddUserOnlyTool()`
- 工具调用解析：`ParseMessage()` 解析 `payload`（标准 JSON-RPC 2.0 格式）
- 支持分页工具列表（`cursor` 机制）
- 提供常用工具：
  - `self.get_device_status`：获取设备状态
  - `self.audio_speaker.set_volume`：设置音量
  - `self.light.set_rgb`：控制灯光
  - 以及用户自定义工具（`user_only` 标记，不向 AI 暴露，仅用户可直接调用）

**MCP 协议交互流程**（参考 `docs/mcp-protocol.md`）：

```
设备启动 → 发送 hello (features: {mcp: true})
后台 → 发送 initialize (capabilities)
设备 → 返回 initialize response (protocolVersion, serverInfo, capabilities)
后台 → 发送 tools/list
设备 → 返回工具列表
后台 → 发送 tools/call (name + arguments)
设备 → 执行工具 → 返回 result / error
```

---

### 3.11 OTA 与激活 — `Ota`

**文件**：`main/ota.h`、`ota.cc`

- 设备首次连接网络后进入激活流程（`ActivationTask()`）：
  1. 检查资产版本（`CheckAssetsVersion()`）
  2. 检查固件新版本（`CheckNewVersion()`，支持重试机制，指数退避）
  3. 初始化协议（`InitializeProtocol()`，根据 OTA 配置选择 MQTT 或 WebSocket）
  4. 显示激活码（`ShowActivationCode()`），播放数字语音提示
  5. 等待用户在 `xiaozhi.me` 控制台输入激活码
  6. 激活成功后进入 `Idle` 状态，释放 OTA 对象，降低功耗
- 固件升级：`UpgradeFirmware()` 使用 `esp_ota_ops` 实现 A/B 分区 OTA 升级
- 资产下载：`Assets::Download()` 从服务器下载字体、表情、背景等资源到 `assets` 分区

---

### 3.12 资产系统 — `Assets`

**文件**：`main/assets.h`、`assets.cc`

- 管理 `assets` 分区中的自定义资源：字体（`.ttf`）、表情（`.gif`/`.jpg`）、背景图、语言包
- 通过 `Settings`（NVS）存储下载 URL 和版本信息
- `Assets::Apply()` 在激活完成后应用新资源到显示系统

---

## 4. 通信协议详解

### 4.1 WebSocket 协议（参考 `docs/websocket.md`）

**握手流程**：

1. 设备发送 `hello` 消息（含 `transport: websocket`、`audio_params`、`features`）
2. 服务器返回 `hello`（含 `transport: websocket`、`session_id`、`audio_params`）
3. 设备设置 `session_id_`，触发 `on_audio_channel_opened_()`
4. 进入语音交互状态

**消息类型**：

| 方向 | 类型 | 描述 |
|------|------|------|
| 设备 → 服务器 | `listen` (start/stop/detect) | 开始/停止监听、唤醒词检测 |
| 设备 → 服务器 | `abort` | 中止说话（含 `reason: wake_word_detected`）|
| 设备 → 服务器 | `mcp` | MCP 协议消息（`payload` 为 JSON-RPC）|
| 服务器 → 设备 | `stt` | 语音识别结果文本 |
| 服务器 → 设备 | `llm` | 大模型响应（含 `emotion` 情绪标签）|
| 服务器 → 设备 | `tts` (start/stop/sentence_start) | TTS 状态和文本片段 |
| 服务器 → 设备 | `system` (reboot) | 系统控制命令 |
| 服务器 → 设备 | `alert` | 警告/通知（`status`, `message`, `emotion`, `sound`）|
| 服务器 → 设备 | `custom` | 自定义消息（需编译选项启用）|

**音频传输**：

- 设备上行：Opus 编码，16K 采样率，60ms 帧时长
- 服务器下行：Opus 编码，可使用 24K 采样率（设备端自动重采样）
- 时间戳用于服务器端 AEC 同步

---

### 4.2 MQTT + UDP 混合协议

- **MQTT**：用于 JSON 消息传输（控制指令、文本、状态同步）
- **UDP**：用于实时音频数据传输（低延迟）
- AES 加密保护音频数据
- 自动重连机制（60 秒间隔）
- 服务器回复 `hello` 后同步 `audio_params`

---

## 5. 数据流与任务调度

### 5.1 主任务（`Application::Run()`）

- 优先级 10，运行在 `app_main` 默认任务中
- 使用 `portMAX_DELAY` 的 `xEventGroupWaitBits()` 阻塞等待所有事件
- 每次唤醒后按事件位顺序处理（先错误/网络，再状态变化，再音频、调度、时钟）
- `Schedule()` 回调在 `MAIN_EVENT_SCHEDULE` 处理阶段执行，确保全部在主任务上下文完成

### 5.2 音频任务优先级

| 任务 | 优先级 | 核心绑定 | 说明 |
|------|--------|----------|------|
| `audio_input` | 8 | 0 | 最高优先级，确保麦克风数据不丢失 |
| `audio_output` | 4 | — | 播放任务，次高优先级 |
| `opus_codec` | 2 | — | 编解码任务，较低优先级 |

---

## 6. 代码风格与构建系统

### 6.1 代码规范

- 使用 Google C++ 代码风格（参考 `.clang-format`）
- 命名约定：类名 `CamelCase`，函数名 `CamelCase`（与常见 C 风格不同），成员变量后缀 `_`
- 头文件使用 `#ifndef` 宏保护（部分文件使用 `#pragma once` 风格的替代）

### 6.2 构建配置

- `CMakeLists.txt`：顶层构建配置，包含 `idf_component.yml`
- `main/CMakeLists.txt`：主应用构建规则
- `sdkconfig.defaults`：默认 ESP-IDF 配置，支持不同芯片（`.esp32`、`.esp32c3`、`.esp32s3`、`.esp32p4`、`.esp32c6`、`.esp32c5`）
- `Kconfig.projbuild`：项目自定义配置选项（如 `CONFIG_USE_AUDIO_PROCESSOR`、`CONFIG_USE_DEVICE_AEC`、`CONFIG_USE_SERVER_AEC`、`CONFIG_SEND_WAKE_WORD_DATA`、`CONFIG_RECEIVE_CUSTOM_MESSAGE`）
- 分区表：`partitions/` 目录定义应用、数据、资产（assets）、OTA 分区布局，v2 版本与 v1 不兼容

---

## 7. 关键设计模式总结

| 模式 | 应用位置 | 说明 |
|------|----------|------|
| **Singleton** | `Application`, `Board`, `McpServer`, `Assets` | 全局唯一实例访问 |
| **Observer / Listener** | `DeviceStateMachine`, `AudioService` 回调 | 状态变化通知 |
| **Strategy / 抽象工厂** | `Protocol`（Websocket/Mqtt）、`Board`（各开发板） | 运行时策略切换 |
| **抽象基类 / 接口** | `Protocol`, `AudioProcessor`, `WakeWord`, `Display`, `AudioCodec` | 硬件/协议解耦 |
| **事件驱动** | `Application::Run()`、`AudioService` 任务组 | FreeRTOS EventGroup 协同 |
| **生产者-消费者** | `AudioService` 编码/解码/播放队列 | 多任务安全数据流 |
| **状态机** | `DeviceStateMachine` | 严格控制设备行为流转 |

---

## 8. 系统启动与运行时序图（简化）

```mermaid
sequenceDiagram
    participant Main as app_main
    participant App as Application
    participant Board as Board
    participant Audio as AudioService
    participant Net as Network
    participant Protocol as Protocol
    participant Server as Server

    Main->>App: Initialize()
    App->>Board: SetupUI / GetAudioCodec / GetDisplay
    App->>Audio: Initialize(codec) / Start()
    App->>Audio: SetCallbacks()
    App->>App: Start clock timer
    App->>App: Add MCP tools
    App->>Board: StartNetwork() (异步)
    App->>App: Run() (永不返回)

    Note over App,Server: 网络连接成功 → MAIN_EVENT_NETWORK_CONNECTED
    App->>App: HandleNetworkConnectedEvent()
    App->>App: SetDeviceState(Activating)
    App->>App: ActivationTask() (后台任务)
    Note over App,Server: 检查版本 → 初始化协议 → 等待激活
    Note over App,Server: 激活完成 → MAIN_EVENT_ACTIVATION_DONE
    App->>App: SetDeviceState(Idle) → 释放 OTA → 低功耗

    Note over App,Server: 用户触发/唤醒词 → ToggleChat / WakeWordDetected
    App->>App: SetDeviceState(Connecting)
    App->>Protocol: OpenAudioChannel()
    Protocol->>Server: WebSocket 连接 + hello
    Server->>Protocol: hello + session_id
    Protocol->>App: OnAudioChannelOpened()
    App->>App: SetDeviceState(Listening)
    App->>Audio: EnableVoiceProcessing(true)
    App->>Protocol: SendStartListening()

    loop 语音交互循环
        App->>Audio: 读取麦克风数据 → 编码 → 发送队列
        App->>Protocol: SendAudio()
        Protocol->>Server: Opus 二进制帧
        Server->>Protocol: STT / LLM / TTS / MCP 消息
        Protocol->>App: OnIncomingJson()
        App->>Audio: PushPacketToDecodeQueue() (TTS 音频)
        Audio->>Board: 播放扬声器
    end
```

---

## 9. 安全与错误处理

- **协议错误**：`Protocol::SetError()` 触发 `MAIN_EVENT_ERROR`，应用显示错误提示并回到 `Idle`
- **网络断开**：`HandleNetworkDisconnectedEvent()` 关闭音频通道、清理协议资源
- **状态非法转换**：`DeviceStateMachine::TransitionTo()` 返回 `false`，防止非法跳转
- **音频超时**：`Protocol::IsTimeout()` 检测 120 秒内无数据则认为通道超时
- **重试机制**：`CheckNewVersion()` 使用指数退避重试（最大 10 次）
- **激活码输入超时**：`ActivationTask()` 中每 10 秒尝试激活一次，若状态已回到 `Idle` 则退出

---

## 10. 扩展与定制点

1. **新增开发板**：实现 `Board` 子类，定义 `BOARD_NAME`、`config.json`、硬件引脚映射
2. **新增协议**：继承 `Protocol` 抽象类，实现 `Start()`、`SendAudio()` 等方法
3. **新增音频处理**：实现 `AudioProcessor` 接口，支持自定义前处理算法
4. **新增唤醒词**：提供 `.srmodel` 模型文件，通过 `models_list_` 加载
5. **新增显示**：继承 `Display` 抽象类，适配不同屏幕尺寸和驱动
6. **自定义 MCP 工具**：通过 `McpServer::AddTool()` 注册，支持 JSON-RPC 2.0 调用

---

## 11. 结论

`xiaozhi-esp` 是一个高度模块化、可扩展的 ESP32 AI 语音助手固件，其架构特点总结为：

- **清晰的分层抽象**：应用 → 协议 → 音频 → 硬件，层间依赖最小化
- **事件驱动 + 状态机**：主控制流简洁可维护，状态转换严格可控
- **多任务音频流水线**：麦克风输入、Opus 编解码、扬声器播放并行处理，保证低延迟
- **协议可插拔**：WebSocket / MQTT 双协议支持，二进制协议版本灵活
- **硬件抽象**：支持 70+ 开发板，通过 `Board` 工厂模式快速适配
- **MCP 标准化控制**：设备与云端通过标准 JSON-RPC 协议交互，支持工具发现与调用

该架构在资源受限的 ESP32 平台上实现了复杂的实时语音 AI 交互，具有良好的可维护性和可扩展性。

---

*分析完成于 2026-08-04，基于 `arena/019fca8a-xiaozhi-esp` 分支*
