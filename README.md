# DSP Platform

数字滤波器设计与信号频谱分析平台（Digital Filter Design & Signal Spectrum Analysis Platform）。

## 项目简介

本项目提供一个以插件化架构为核心的信号处理平台，包含：

- 数字滤波器设计（FIR / IIR）
- 频谱分析（FFT / STFT / PSD）
- 测量指标分析（如 THD / SNR / SFDR / SINAD / ENOB）
- 数据导入导出（WAV / CSV / MAT / BIN）
- 多插件扩展能力（AI 助手、压力测试、HIL Twin、UX 生态等）
- GUI 桌面应用入口

## 目录结构

```text
.
├── main.py                 # 程序入口
├── core/                   # 核心模块（事件总线、插件管理、协议定义等）
├── gui/                    # 图形界面
├── plugins/                # 插件目录
├── api/                    # API 服务
├── io_manager/             # 文件导入导出与项目管理
├── utils/                  # 通用工具
└── tests/                  # 测试用例
```

## 环境要求

- Python 3.7+
- 依赖见 `requirements.txt`

## 安装依赖

```bash
pip install -r requirements.txt
```

## 运行方式

```bash
python main.py
```

## 运行测试

```bash
pytest -q
```

## 开发说明

- 插件通过 `manifest.json` 声明元信息与入口类。
- 插件间通信通过 `core/event_bus.py` 的事件总线完成。
- 若新增插件，请保持 `plugins/<plugin_id>/` 的现有结构并补充测试。

## 许可证

当前仓库未显式声明 License，如需开源发布请补充 LICENSE 文件。
