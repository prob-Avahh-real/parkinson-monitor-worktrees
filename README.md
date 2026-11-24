# parkinson-monitor.worktrees

`parkinson-monitor` 的历史 Git Worktree 归档容器（`copilot-worktree-2026-05-31T21-34-30`），位于 `archive/iot-firmware/parkinson-monitor.worktrees`。

## 工程说明

- 子目录 `copilot-worktree-2026-05-31T21-34-30/` 为基于 Flutter + BLE 穿戴传感器的帕金森震颤实时监测（50Hz 加速度计/陀螺仪采样）历史工作树快照，含 `android/` 与 `ios/` 原生壳及单元测试
- 主归档工程请参见兄弟项目，本目录默认冻结、仅保留历史快照可追溯性

## 目标平台（Target 判定）

- **移动端**：需要（Flutter `android/` + `ios/`）
- **智能硬件**：需要（BLE 穿戴传感器 50Hz 运动采集）

## 验证命令

```bash
cd copilot-worktree-2026-05-31T21-34-30
flutter pub get
flutter test
```
